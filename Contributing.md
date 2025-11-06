# Contributing to Daphne

Thank you for your interest in contributing to Daphne! This self-synchronizing byte stream cipher project welcomes contributions from cryptographers, developers, security researchers, and documentation writers.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Contribution Areas](#contribution-areas)
- [Pull Request Process](#pull-request-process)
- [Testing Guidelines](#testing-guidelines)
- [Cryptographic Considerations](#cryptographic-considerations)
- [Documentation Standards](#documentation-standards)
- [Community](#community)

---

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. Be respectful, professional, and considerate in all interactions. Harassment or discrimination of any kind will not be tolerated.

---

## Getting Started

### Prerequisites

You'll need one or both of these toolchains depending on which implementation you're working with:

**For Rust implementation:**
- Rust 1.70 or later
- Cargo (comes with Rust)

**For Haskell implementation:**
- GHC 9.0 or later
- Stack

### Cloning the Repository

```bash
git clone https://github.com/phma/daphne.git
cd daphne
```

---

## Development Setup

### Rust Setup

1. Install Rust from [rustup.rs](https://rustup.rs/)
2. Build the project:
```bash
cargo build
```
3. Run the implementation:
```bash
cargo run
```
4. Run tests:
```bash
cargo test
```

### Haskell Setup

1. Install Stack from [haskellstack.org](https://docs.haskellstack.org/)
2. Build the project:
```bash
stack build
```
3. Run in REPL:
```bash
stack ghci
```
4. Run tests:
```bash
stack test
```

### Running Both Implementations

Use the provided test script to verify both implementations produce identical results:

```bash
./test.sh
```

This is critical before submitting any changes to the cipher logic.

---

## How to Contribute

### Reporting Issues

- Check existing issues first to avoid duplicates
- Use the issue template if available
- Include:
  - Clear description of the problem
  - Steps to reproduce
  - Expected vs actual behavior
  - System information (OS, Rust/Haskell version)
  - For security issues, see [Security Policy](#security-vulnerabilities)

### Suggesting Enhancements

- Open an issue with the "enhancement" label
- Explain the use case and benefits
- Consider backward compatibility
- For cryptographic changes, provide theoretical justification

### Security Vulnerabilities

**CRITICAL:** Do not open public issues for security vulnerabilities.

Email security concerns privately to: phma@bezitopo.org

Include:
- Detailed description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Suggested fix if available

We aim to respond within 48 hours and will coordinate disclosure responsibly.

---

## Contribution Areas

### 1. Core Cipher Implementation

**What we need:**
- Performance optimizations (SIMD, assembly)
- Constant-time operation improvements
- Side-channel resistance enhancements
- Platform-specific optimizations

**Requirements:**
- Must maintain identical output across both Rust and Haskell implementations
- All changes must pass `./test.sh`
- Performance benchmarks should be included
- Constant-time operations must be verified

**Example contributions:**
```rust
// Adding SIMD acceleration for gantlope operation
#[cfg(target_feature = "avx2")]
fn gantlope_simd(accumulator: &[u8], key: &[u8], shift_reg: &[u8]) -> [u8; 2] {
    // Implementation here
}
```

### 2. Test Coverage

**What we need:**
- Known Answer Tests (KAT)
- Edge case testing
- Fuzzing infrastructure
- Property-based tests
- Resynchronization test vectors

**Example test case:**
```rust
#[test]
fn test_resync_after_loss() {
    let key = [0u8; 16];
    let plaintext = b"Hello, world! This is a test message.";
    
    // Encrypt full message
    let ciphertext = encrypt(&key, plaintext);
    
    // Simulate packet loss - start decryption from byte 20
    let partial_decrypt = decrypt_from_position(&key, &ciphertext[20..], 20);
    
    // Should resynchronize after shift_register_size bytes
    assert_eq!(partial_decrypt[16..], plaintext[36..]);
}
```

### 3. Additional Language Implementations

**Priority implementations:**
- C (for embedded systems and FFI)
- Python (via PyO3 bindings)
- WebAssembly (for browser applications)
- Go (for network applications)

**Requirements:**
- Must match reference implementation output exactly
- Include comprehensive test suite
- Follow language-specific best practices
- Include benchmarks
- Provide clear build instructions

### 4. Documentation

**What we need:**
- Code comments explaining the gantlope mechanism
- API documentation
- Cryptographic specification document
- Implementation guide for new languages
- Security considerations document
- Use case examples
- Performance tuning guide

**Example documentation:**
```rust
/// Runs the gantlope operation on the accumulator.
///
/// The accumulator "runs the gantlope" (runs the gauntlet) between
/// the key bytes and the shift register containing previous ciphertext
/// bytes. This produces two keystream bytes through:
/// 1. Two different multiplicative operations
/// 2. S-box substitution
///
/// # Arguments
/// * `accumulator` - Current accumulator state
/// * `key` - Encryption key (16+ bytes)
/// * `shift_reg` - Previous ciphertext bytes
///
/// # Returns
/// Two keystream bytes used for encryption
fn run_gantlope(accumulator: &[u8], key: &[u8], shift_reg: &[u8]) -> [u8; 2]
```

### 5. Benchmarking and Performance Analysis

**What we need:**
- Comprehensive benchmark suite
- Comparison with other ciphers (AES, ChaCha20)
- Platform-specific benchmarks
- Memory usage analysis
- Cache behavior profiling

**Example benchmark:**
```rust
#[bench]
fn bench_encrypt_1mb(b: &mut Bencher) {
    let key = [0u8; 16];
    let data = vec![0u8; 1024 * 1024];
    
    b.iter(|| {
        encrypt(&key, &data)
    });
}
```

### 6. Security Analysis

**What we need:**
- Formal security proofs
- Side-channel analysis
- Timing attack resistance verification
- Differential cryptanalysis studies
- Statistical randomness testing

**Contribution process:**
1. Conduct analysis
2. Document methodology
3. Present findings in `docs/security/`
4. If vulnerabilities found, follow responsible disclosure

### 7. Integration Examples

**What we need:**
- Network protocol integration examples
- VoIP encryption example
- IoT device example
- File encryption utility
- Streaming encryption demo

---

## Pull Request Process

### Before Submitting

1. **Run all tests:**
```bash
./test.sh
cargo test
stack test
```

2. **Check code formatting:**
```bash
cargo fmt --check  # Rust
ormolu --mode check .  # Haskell
```

3. **Run linters:**
```bash
cargo clippy  # Rust
hlint .  # Haskell
```

4. **Update documentation** for any API changes

5. **Add tests** for new functionality

### PR Guidelines

- **Title:** Clear, concise description (e.g., "Add SIMD optimization for gantlope")
- **Description:** 
  - What changes were made
  - Why they were necessary
  - How they were tested
  - Any breaking changes
  - Related issues (use "Fixes #123")

### PR Template

```markdown
## Description
Brief description of changes

## Motivation
Why this change is needed

## Testing
- [ ] Rust tests pass
- [ ] Haskell tests pass
- [ ] Both implementations produce identical output
- [ ] New tests added for new functionality
- [ ] Benchmarks included (if applicable)

## Checklist
- [ ] Code follows project style guidelines
- [ ] Documentation updated
- [ ] No security implications (or security team notified)
- [ ] Backward compatible (or migration guide provided)

## Related Issues
Fixes #(issue number)
```

### Review Process

1. Automated tests must pass
2. At least one maintainer review required
3. For cryptographic changes, security review required
4. Address all review comments
5. Maintainer will merge when approved

---

## Testing Guidelines

### Unit Tests

Each function should have tests covering:
- Normal operation
- Edge cases (empty input, maximum values)
- Error conditions
- Boundary conditions

### Integration Tests

- Encrypt/decrypt full messages
- Resynchronization after various loss patterns
- Different key lengths
- Large data sets

### Property-Based Tests

Using QuickCheck (Haskell) or proptest (Rust):

```rust
proptest! {
    #[test]
    fn encrypt_decrypt_identity(plaintext in prop::collection::vec(any::<u8>(), 0..1000)) {
        let key = [0u8; 16];
        let ciphertext = encrypt(&key, &plaintext);
        let decrypted = decrypt(&key, &ciphertext);
        prop_assert_eq!(plaintext, decrypted);
    }
}
```

### Resynchronization Tests

Critical for Daphne's self-synchronizing property:

```rust
#[test]
fn test_resync_various_positions() {
    for loss_position in (0..100).step_by(10) {
        // Test resynchronization starting at different positions
    }
}
```

---

## Cryptographic Considerations

### Critical Requirements

1. **Determinism:** Same input must always produce same output
2. **Constant-time operations:** Prevent timing attacks
3. **No key-dependent branches:** Avoid cache-timing vulnerabilities
4. **Secure random key generation:** Never hardcode keys
5. **Implementation agreement:** Rust and Haskell must match exactly

### What NOT to Do

❌ Use non-constant-time operations for secret data  
❌ Add key-dependent conditional branches  
❌ Introduce timing variations based on key or plaintext  
❌ Modify core cipher without cryptographic justification  
❌ Reuse nonces or IVs  
❌ Weaken security for performance without analysis  

### What TO Do

✅ Use constant-time comparisons and operations  
✅ Document all cryptographic assumptions  
✅ Provide security analysis for changes  
✅ Test against known attack vectors  
✅ Follow established cryptographic engineering practices  

---

## Documentation Standards

### Code Comments

- Explain *why*, not just *what*
- Document cryptographic properties
- Reference specifications or papers
- Explain non-obvious optimizations

### API Documentation

- Include usage examples
- Document error conditions
- Explain security implications
- Provide performance characteristics

### Example:

```rust
/// Encrypts a plaintext byte using the current cipher state.
///
/// This is the core of Daphne's self-synchronizing mechanism. The plaintext
/// byte is added to the accumulator, which runs the gantlope between the key
/// and shift register, producing two keystream bytes. These encrypt the
/// plaintext using two multiplications and an S-box.
///
/// # Security Considerations
/// - This function is constant-time with respect to the plaintext
/// - The shift register must contain at least N previous ciphertext bytes
/// - Keys should be generated using cryptographically secure random sources
///
/// # Performance
/// - Time complexity: O(key_length + shift_register_size)
/// - Space complexity: O(1) additional memory
///
/// # Examples
/// ```
/// let mut cipher = Daphne::new(&key);
/// let ciphertext_byte = cipher.encrypt_byte(b'A');
/// ```
pub fn encrypt_byte(&mut self, plaintext: u8) -> u8
```

---

## Community

### Communication Channels

- **GitHub Issues:** Bug reports, feature requests
- **GitHub Discussions:** General questions, ideas, help
- **Pull Requests:** Code contributions and reviews

### Getting Help

- Check existing documentation first
- Search closed issues for similar problems
- Ask questions in GitHub Discussions
- Be specific and provide context

### Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Credited in release notes
- Acknowledged in academic papers (if applicable)

---

## Development Workflow

### Feature Development

1. **Create an issue** describing the feature
2. **Fork the repository**
3. **Create a feature branch:** `git checkout -b feature/your-feature-name`
4. **Implement changes** with tests
5. **Run test suite:** `./test.sh`
6. **Commit with clear messages:**
   ```
   Add SIMD acceleration for gantlope operation
   
   - Implement AVX2 version for x86_64
   - Add runtime CPU feature detection
   - Include benchmarks showing 3x speedup
   - Maintain constant-time guarantees
   ```
7. **Push to your fork**
8. **Open pull request**

### Bug Fixes

1. **Verify the bug** by creating a failing test
2. **Fix the bug**
3. **Ensure the test now passes**
4. **Submit PR** with the test and fix

---

## Style Guidelines

### Rust

- Follow `rustfmt` default configuration
- Use `clippy` and address all warnings
- Prefer explicit types for cryptographic operations
- Use descriptive variable names
- Maximum 100 characters per line

### Haskell

- Follow `ormolu` formatting
- Use `hlint` suggestions
- Prefer pure functions
- Document type signatures
- Use meaningful function names

### Git Commits

- Use present tense ("Add feature" not "Added feature")
- First line: 50 characters or less
- Reference issues and PRs where relevant
- Include "Breaking:" prefix for breaking changes

---

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (GPLv3).

---

## Questions?

Don't hesitate to ask questions by:
- Opening a GitHub Discussion
- Commenting on relevant issues
- Reaching out to maintainers

We appreciate all contributions, whether it's code, documentation, bug reports, or suggestions!

---

## Acknowledgments

Thank you to all contributors who help make Daphne a robust, secure, and practical self-synchronizing cipher!