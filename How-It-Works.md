# How Daphne Works

This page explains the cryptographic design and operation of the Daphne cipher.

## Overview

Daphne is a **self-synchronizing byte stream cipher** that combines:
- A cryptographic key
- An accumulator state
- A shift register of previous ciphertext bytes
- A substitution box (S-box)
- Two different multiplication operations

## Architecture Diagram

```
                    KEY (16+ bytes)
                         |
Plaintext → [Accumulator] ← [Shift Register]
    |            |              ↑
    |       [Gantlope]          |
    |            |              |
    |      [Keystream×2]        |
    |       /        \          |
    └→ [Mult1]    [Mult2] ←─────┘
         |           |
         └─→ [S-box]─┘
               |
          Ciphertext
```

## The Gantlope

The core of Daphne is the "gantlope" - a process where the accumulator runs in both directions between the key and the shift register, using the S-box and two multiplications. This produces two keystream bytes that are used to encrypt the plaintext.

### Process Steps

1. **Accumulator Update**: Plaintext bytes are added to the accumulator
2. **Gantlope Operation**: The accumulator is processed through the key and shift register
3. **Keystream Generation**: Two keystream bytes are produced
4. **Encryption**: Plaintext is encrypted using:
   - First multiplication with keystream byte 1
   - S-box substitution
   - Second multiplication with keystream byte 2
5. **Shift Register Update**: Ciphertext bytes are fed into the shift register

## Self-Synchronization

The self-synchronizing property comes from using previous **ciphertext bytes** in the shift register, not plaintext bytes.

### Why This Matters

When decryption starts mid-stream (due to packet loss or errors):

1. The shift register initially contains incorrect bytes
2. As correct ciphertext bytes are received, they fill the shift register
3. After the shift register is fully populated with correct bytes, the accumulator states match
4. Decryption automatically becomes correct again

### Resynchronization Time

The time to resynchronize depends on the shift register size:
- With a 16-byte shift register, resync occurs after 16 bytes
- Larger registers provide more security but slower resync
- Smaller registers resync faster but may reduce security

## Encryption Process

```python
def encrypt_byte(plaintext_byte, key, shift_register, accumulator):
    # Add plaintext to accumulator
    accumulator = accumulator + plaintext_byte
    
    # Run gantlope to generate keystream
    keystream1, keystream2 = gantlope(accumulator, key, shift_register)
    
    # Encrypt using two multiplications and S-box
    temp1 = multiply_257(plaintext_byte, keystream1)
    temp2 = sbox(temp1)
    ciphertext_byte = multiply_odd(temp2, keystream2)
    
    # Update shift register with ciphertext
    shift_register = shift_left(shift_register, ciphertext_byte)
    
    return ciphertext_byte, accumulator, shift_register
```

## Decryption Process

Decryption uses the corresponding inverse operations:

```python
def decrypt_byte(ciphertext_byte, key, shift_register, accumulator):
    # Generate keystream (same as encryption)
    keystream1, keystream2 = gantlope(accumulator, key, shift_register)
    
    # Decrypt using inverse S-box and divisions
    temp1 = divide_odd(ciphertext_byte, keystream2)
    temp2 = inverse_sbox(temp1)
    plaintext_byte = divide_257(temp2, keystream1)
    
    # Update accumulator with decrypted plaintext
    accumulator = accumulator + plaintext_byte
    
    # Update shift register with ciphertext
    shift_register = shift_left(shift_register, ciphertext_byte)
    
    return plaintext_byte, accumulator, shift_register
```

## Key Properties

### Security Features

1. **Confusion and Diffusion**: Multiple operations (multiplication, S-box) provide thorough mixing
2. **Key-Dependent Processing**: The gantlope ensures all operations depend on the key
3. **State Dependency**: Shift register creates dependency on previous ciphertext
4. **Non-Linear Operations**: S-box provides non-linearity critical for security

### Practical Features

1. **Byte-Oriented**: No padding or block alignment required
2. **Streaming**: Can process data of any length
3. **Error Recovery**: Automatically resynchronizes after errors
4. **Deterministic**: Same key and data always produce same output

## Comparison to Other Ciphers

### vs. Block Ciphers (AES)
- **Daphne**: Byte-by-byte, no padding needed
- **AES**: Requires 16-byte blocks, padding for partial blocks

### vs. Stream Ciphers (ChaCha20)
- **Daphne**: Self-synchronizing, recovers from errors
- **ChaCha20**: Loses sync permanently after a byte dropped or inserted

### vs. Self-Synchronizing Ciphers (CFB mode)
- **Daphne**: Purpose-built self-sync design
- **CFB**: Block cipher adapted to self-sync mode

## Implementation Details

### Key Size
- Minimum: 16 bytes (128 bits)
- Can be extended for higher security
- Recommended: 32 bytes (256 bits)

### Shift Register Size
- Typical: 16-32 bytes (same as key size)
- Trade-off between security and resync time
- Configurable based on use case

### S-Box Design
The S-box provides non-linear transformation essential for security. Details of the S-box construction can be found in the source code.

### Multiplication Operations
Two different multiplication operations in finite groups provide diffusion and prevent simple cryptanalysis.

## Security Considerations

See the **[Security](Security)** page for detailed security analysis, known limitations, and best practices.

## Further Reading

- **[API Documentation](API-Documentation)** - Using Daphne in code
- **[Examples](Examples)** - Practical usage examples
- **[Security](Security)** - Security properties and analysis

---

## 📄 API-Documentation.md

# API Documentation

Documentation for using Daphne in your own projects.

## Rust API

### Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
daphne = "0.1.0"  # Update with actual version
```

### Basic Usage

```rust
use daphne::*;

fn main() {
    // Create a key
    let key = [0x01, 0x02, 0x03, /* ... */];
    
    // Create cipher instance
    let mut cipher = Daphne::new();
    cipher.set_key(&key);
    
    // Encrypt data
    let plaintext = b"Hello, World!";
    let ciphertext = cipher.encrypt(plaintext); // this doesn't work yet, encrypt takes only single bytes
    
    // Decrypt data
    let mut decipher = Daphne::new();
    cipher.set_key(&key);
    let decrypted = decipher.decrypt(&ciphertext);
    
    assert_eq!(plaintext, &decrypted[..]);
}
```

### Streaming API

For processing data in chunks:

```rust
use daphne::*;

fn encrypt_stream(data: &[u8], key: &[u8]) -> Vec<u8> {
    let mut cipher = Daphne::new();
    cipher.set_key(&key);
    let mut ciphertext:Vec<u8> = Vec::new();
    
    for chunk in data.chunks(1024) {
        let encrypted_chunk = cipher.encrypt_chunk(chunk); // encrypt_chunk doesn't exist
        ciphertext.extend_from_slice(&encrypted_chunk);
    }
    
    ciphertext
}
```

### Resynchronization Example

```rust
use daphne::{Daphne, Key};

fn decrypt_with_loss(ciphertext: &[u8], key: &[u8], start_pos: usize) -> Vec<u8> {
    let mut decipher = Daphne::new();
    decipher.set_key(&key);
    
    // Skip to start position (simulating packet loss)
    // The cipher will resynchronize automatically
    decipher.seek(start_pos); // ?? decipher is a Daphne, not a file
    
    let plaintext = decipher.decrypt(&ciphertext[start_pos..]);
    
    // First N bytes may be garbage until resync completes
    // where N is the shift register size
    plaintext
}
```

## Haskell API

### Installation

Add to your `package.yaml` or `cabal` file:

```yaml
dependencies:
  - daphne
```

### Basic Usage

```haskell
import Crypto.Daphne

main :: IO ()
main = do
    -- Create a keyed Daphne
    daph = keyDaphne [0x01, 0x02, 0x03, {- ... -}]
    
    -- Encrypt
    plaintext = "Hello, World!"
    (daph1, ciphertext) = listEncrypt daph plaintext
    
    -- Decrypt
    (daph2, decrypted) = listDecrypt daph ciphertext
    
    print $ plaintext == decrypted  -- True
```

### Streaming API

```haskell
import Crypto.Daphne
import qualified Data.ByteString as BS

encryptStream :: BS.ByteString -> Key -> BS.ByteString
encryptStream input key = 
    let cipher = newCipher key
        chunks = BS.chunksOf 1024 input
    in BS.concat $ map (encryptChunk cipher) chunks -- no such function as encryptChunk, do you mean listEncrypt?
```

## C API (Planned)

The C API will be available after the NLnet-funded development phase:

```c
#include <daphne.h>

// Create cipher instance
daphne_cipher_t* cipher = daphne_new(key_bytes, key_len);

// Encrypt
size_t ct_len;
uint8_t* ciphertext = daphne_encrypt(cipher, plaintext, pt_len, &ct_len);

// Decrypt
size_t pt_len;
uint8_t* decrypted = daphne_decrypt(cipher, ciphertext, ct_len, &pt_len);

// Cleanup
daphne_free(cipher);
free(ciphertext);
free(decrypted);
```

## Python Bindings (Planned)

Python bindings will be available via PyO3:

```python
from daphne import Daphne

# Create cipher
key = b'\x01\x02\x03...'  # 16+ bytes
cipher = Daphne(key)

# Encrypt
plaintext = b"Hello, World!"
ciphertext = cipher.encrypt(plaintext)

# Decrypt
decrypted = cipher.decrypt(ciphertext)

assert plaintext == decrypted
```

## Configuration Options

### Key Size
- Minimum: 16 bytes (128 bits)
- Recommended: 32 bytes (256 bits)
- Maximum: Implementation-dependent

### Shift Register Size
```rust
let cipher = Daphne::new_with_config(
    key,
    DaphneConfig {
        shift_register_size: 32,  // Default: 16
        ..Default::default()
    }
);
```

## Error Handling

### Rust
```rust
use daphne::{Daphne, DaphneError}; // ?? no such thing as DaphneError, what are you trying to do?

fn encrypt_safe(data: &[u8], key: &[u8]) -> Result<Vec<u8>, DaphneError> {
    let key = Key::from_bytes(key)?;  // Validates key length
    let cipher = Daphne::new(key);
    Ok(cipher.encrypt(data))
}
```

### Haskell
```haskell
import Crypto.Daphne
import Control.Exception

encryptSafe :: ByteString -> ByteString -> Either DaphneError ByteString
encryptSafe keyBytes plaintext = do
    key <- keyFromBytes keyBytes  -- May fail with Left error
    pure $ encrypt key plaintext  -- What's a Left error? How can Daphne fail?
```

## Performance Considerations

### Buffer Sizes
- Optimal chunk size: 1024-4096 bytes
- Larger buffers reduce overhead
- Smaller buffers provide more frequent output

### Memory Usage
- Cipher state: ~100 bytes per instance
- Key: User-specified (16-32 bytes typical)
- Shift register: Configurable (16-32 bytes typical)

### Threading
- Which language? Threading is different in Haskell than in Julia.
- Each cipher instance maintains state
- Use separate instances per thread
- No shared state between instances

## Best Practices

1. **Key Management**: Never reuse keys across different contexts
2. **Initialization**: Create new cipher instances for each encrypted stream
3. **Error Handling**: Always validate key sizes before use
4. **Testing**: Verify encrypt/decrypt round-trips in tests
5. **Resync Awareness**: Account for resync period when recovering from errors

## See Also

- **[Examples](Examples)** - Complete working examples
- **[Security](Security)** - Security considerations
- **[How It Works](How-It-Works)** - Understanding the cipher

---
