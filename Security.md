# Security

Security properties, analysis, and best practices for using Daphne.

## ⚠️ Current Status

**Daphne is currently in development and has NOT undergone professional security auditing.**

Do not use Daphne for production systems or sensitive data until:
1. Professional cryptographic audit is completed
2. Formal security analysis is published
3. Peer review from cryptographic community
4. Version 1.0 is officially released

## Security Properties

### Design Goals

1. **Confidentiality**: Prevent unauthorized access to plaintext
2. **Self-Synchronization**: Automatic recovery from transmission errors
3. **Forward Security**: Compromise at time T should not affect security before T
4. **Key-Dependent Operations**: All operations depend on the secret key

### Cryptographic Primitives

- **S-Box**: Provides non-linear transformation, via a twisted function
- **Multiplication Operations**: Two different operations in finite field
- **Gantlope**: Key-dependent mixing function
- **Accumulator**: State that depends on all previous plaintext
- **Shift Register**: Depends on previous ciphertext for self-sync

## Known Limitations

### 1. Not Authenticated Encryption

Daphne provides **encryption only**, not authentication. It cannot:
- Detect tampering with ciphertext
- Prevent message modification
- Verify message integrity

**Mitigation**: Always use Daphne with a separate MAC (Message Authentication Code):
```
ciphertext = Daphne.encrypt(plaintext)
mac = HMAC-SHA256(key_mac, ciphertext)
send(ciphertext || mac)
```

### 2. Resynchronization Window Vulnerability

During the resynchronization period (while shift register is being filled), decryption produces garbage output. This could potentially leak information about:
- When transmission errors occurred
- The shift register size
- Timing of resynchronization

**Mitigation**: 
- Use appropriate shift register sizes for your threat model
- Consider adding protocol-level sequence numbers
- Monitor for excessive resynchronization events

### 3. No Built-in IV/Nonce

Daphne currently does not specify initialization vector (IV) handling. Reusing a key without proper IV management could compromise security.

**Mitigation**: 
- Use unique keys for each session
- Implement protocol-level session IDs
- Never encrypt the same data twice with the same key

### 4. Side-Channel Considerations

The current implementation has not been hardened against:
- Timing attacks
- Cache-timing attacks
- Power analysis
- Electromagnetic emanation

**Status**: Side-channel resistance is a planned improvement in the NLnet-funded security audit phase.

## Threat Model

### What Daphne Protects Against

✅ Passive eavesdropping on encrypted data
✅ Known-plaintext attacks (pending security proof)
✅ Chosen-plaintext attacks (pending security proof)
✅ Synchronization loss due to transmission errors

### What Daphne Does NOT Protect Against

❌ Active tampering with ciphertext (no authentication)
❌ Side-channel attacks (not yet hardened)
❌ Weak key generation (user's responsibility)
❌ Key compromise (like all ciphers)
❌ Traffic analysis (packet sizes, timing visible)

## Best Practices

### Key Management

1. **Key Generation**
   ```rust
   use rand::RngCore;
   
   let mut key = [0u8; 32];
   rand::thread_rng().fill_bytes(&mut key);
   ```

2. **Key Storage**: Use secure key storage (OS keychain, HSM, etc.)

3. **Key Rotation**: Rotate keys periodically based on data volume and threat model

4. **Key Derivation**: Use proper KDF (e.g., HKDF) to derive session keys

### Protocol Integration

1. **Use with Authentication**:
   ```
   E-then-MAC approach:
   1. ciphertext = Daphne.encrypt(plaintext)
   2. mac = HMAC-SHA256(mac_key, ciphertext)
   3. send(ciphertext || mac)
   ```

2. **Session Management**:
   - Use unique keys per session
   - Include session identifiers
   - Implement proper handshake protocol

3. **Error Handling**:
   - Don't leak information through error messages
   - Handle resynchronization gracefully
   - Log security-relevant events

### Implementation Guidelines

1. **Constant-Time Operations**: Where possible, use constant-time implementations
2. **Memory Clearing**: Zeroize sensitive data after use
3. **Error States**: Handle all error conditions securely
4. **Input Validation**: Validate all inputs, especially key sizes

## Planned Security Improvements

As part of the NLnet-funded development:

### 1. Professional Security Audit (Month 1-2)
- Comprehensive cryptanalysis
- Implementation review
- Side-channel analysis
- Formal security proof

### 2. Constant-Time Implementation (Month 3-4)
- Timing-attack resistant operations
- Cache-timing hardening
- Use of constant-time primitives

### 3. Formal Specification (Month 2)
- Complete mathematical description
- Security proofs
- Threat model documentation
- Test vector generation

### 4. Side-Channel Hardening (Month 4)
- Power analysis resistance
- Electromagnetic emanation protection
- Fault injection resistance

## Security Reporting

### Current Policy

If you discover a security issue in Daphne:

1. **DO NOT** open a public GitHub issue
2. Email: [security contact - to be established]
3. Use subject line: "Daphne Security Issue"
4. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### Response Timeline

- **48 hours**: Acknowledgment of report
- **7 days**: Initial assessment
- **30 days**: Fix development (if needed)
- **90 days**: Public disclosure (coordinated)

### Hall of Fame

Security researchers who responsibly disclose issues will be acknowledged in:
- SECURITY.md file
- Release notes
- Project website

## Cryptographic Assumptions

Daphne's security depends on:

1. **Computational Hardness**: Breaking the cipher requires computational effort beyond practical limits
2. **S-Box Properties**: The S-box provides adequate confusion
3. **Gantlope Mixing**: The gantlope provides sufficient diffusion
4. **Key Secrecy**: The key remains confidential
5. **Random Key Generation**: Keys are generated with sufficient entropy

## Academic Review

We welcome academic analysis of Daphne's cryptographic properties. If you're conducting research:

- Contact us for collaboration opportunities
- We can provide test vectors and implementation details
- Consider publishing analysis for peer review
- Responsible disclosure for any vulnerabilities found

## Compliance

### Current Status

- ❌ Not FIPS 140-2 validated
- ❌ Not included in TLS/SSL standards
- ❌ Not approved for government use
- ⏳ Security audit pending

### Future Goals

After security audit completion:
- Seek independent validation
- Submit for standardization consideration
- Pursue compliance certifications where appropriate

## References

### Related Work

- Self-synchronizing stream ciphers: [to be added]
- CFB mode analysis: [to be added]
- Stream cipher cryptanalysis: [to be added]

### Security Resources

- **OWASP Cryptographic Storage Cheat Sheet**
- **NIST Guidelines on Cryptography**
- **Crypto101 by Laurens Van Houtven**

## Disclaimer

Daphne is provided "as is" without warranty of any kind. The developers make no claims about the security of Daphne until professional audit is completed. Use at your own risk.

---
