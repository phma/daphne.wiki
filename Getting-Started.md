# Getting Started with Daphne

This guide will help you install and run Daphne on your system.

## Prerequisites

### For Rust Implementation
- Rust 1.70 or later
- Cargo (comes with Rust)

### For Haskell Implementation
- GHC 8.10 or later
- Stack build tool

## Installation

### Installing Rust Implementation

1. **Install Rust** (if not already installed):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2. **Clone the repository**:
```bash
git clone https://github.com/phma/daphne.git
cd daphne
```

3. **Build and run**:
```bash
cargo build --release
cargo run
```

The first time you run Cargo, it may download the crate index (approximately 250MB).

### Installing Haskell Implementation

1. **Install Stack**:
```bash
# On Linux/macOS
curl -sSL https://get.haskellstack.org/ | sh

# Or use your package manager
# Ubuntu/Debian: sudo apt-get install haskell-stack
# macOS: brew install haskell-stack
```

2. **Build and run**:
```bash
cd daphne
stack build
stack exec daphne
```

3. **Interactive REPL**:
```bash
stack ghci
```

## Running Tests

To verify both implementations work correctly and produce identical output:

```bash
./test.sh
```

This script:
1. Runs the Rust implementation
2. Runs the Haskell implementation
3. Compares outputs for consistency
4. Checks for expected byte sequences

## Basic Usage

### Command Line

The Daphne main program doesn't encrypt a file, it runs the test vectors. I think you're thinking of WringTwistree.
```bash
# Encrypt a file
cargo run -- encrypt --key <keyfile> --input plaintext.txt --output ciphertext.bin

# Decrypt a file
cargo run -- decrypt --key <keyfile> --input ciphertext.bin --output decrypted.txt
```

### As a Library

See **[API Documentation](API-Documentation)** for details on using Daphne in your own projects.

## Next Steps

- Learn **[How It Works](How-It-Works)** to understand the cipher design
- Read the **[API Documentation](API-Documentation)** for integration
- Review **[Security](Security)** considerations
- Check out **[Examples](Examples)** for common use cases

## Troubleshooting

### Cargo Takes Forever on First Run
This is normal - Cargo downloads the crate index on first use (~250MB). Subsequent runs will be much faster.

### Stack Fails to Build
Ensure you have sufficient disk space (~1-2GB) for GHC and dependencies.

### Test Script Fails
Make sure both Rust and Haskell implementations are built before running `./test.sh`.

---
