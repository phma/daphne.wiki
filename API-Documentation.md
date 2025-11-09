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
