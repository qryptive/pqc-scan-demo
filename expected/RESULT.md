# Recorded scan result

This is the result of the [recorded run](https://github.com/qryptive/pqc-scan-demo/actions/runs/46533278848), written out so you can read it without
signing in to GitHub. GitHub shows a run's job summary only to signed-in users, and downloading
its report artifact needs a sign-in too.
The full report is [`qryptive-scan-report.json`](qryptive-scan-report.json) in this folder.

Outcome: **COMPLETE**. 6 of 6 files examined. 27 entries: 5 critical, 16 high, 2 low, 4 informational.

| Severity | File | Line | Algorithm | Recommendation |
|---|---|---|---|---|
| critical | `src/go/crypto_legacy.go` | 27 | DES | Replace with AES-256-GCM. This cipher is broken or too weak today, so the risk does not depend on quantum computers. |
| critical | `src/go/crypto_legacy.go` | 38 | RSA | Migrate to ML-KEM for key exchange, ML-DSA for signatures. A 1024-bit RSA key is also too small to be safe against ordinary computers today, so generate at least 2048 bits now whatever the quantum timeline. |
| critical | `src/java/LegacyCryptoService.java` | 43 | DES | Replace with AES-256-GCM. This cipher is broken or too weak today, so the risk does not depend on quantum computers. |
| critical | `src/java/LegacyCryptoService.java` | 48 | RSA | Migrate to ML-KEM for key exchange, ML-DSA for signatures. A 1024-bit RSA key is also too small to be safe against ordinary computers today, so generate at least 2048 bits now whatever the quantum timeline. |
| critical | `src/python/legacy_auth.py` | 21 | RSA | URGENT: Immediate migration required. Migrate to ML-KEM for key exchange, ML-DSA for signatures. Reasoning: RSA-1024 is cryptographically broken by classical computers; Digital signatures are critical for authentication and integrity; Production system requires careful migration planning; Below current minimum recommended key size. Consider hybrid approach for production transition to minimize downtime. Quantum computers capable of breaking this algorithm may emerge within 10-15 years. |
| high | `src/go/crypto_legacy.go` | 17 | MD5 | Replace with SHA-256 or SHA-3, or with Argon2 or bcrypt if it hashes passwords. This hash is broken today by practical collision attacks, so the risk does not depend on quantum computers. |
| high | `src/go/crypto_legacy.go` | 22 | SHA-1 | Replace with SHA-256 or SHA-3, or with Argon2 or bcrypt if it hashes passwords. This hash is broken today by practical collision attacks, so the risk does not depend on quantum computers. |
| high | `src/go/crypto_legacy.go` | 43 | RSA | Migrate to ML-KEM for key exchange, ML-DSA for signatures. |
| high | `src/java/LegacyCryptoService.java` | 26 | MD5 | Replace with SHA-256 or SHA-3, or with Argon2 or bcrypt if it hashes passwords. This hash is broken today by practical collision attacks, so the risk does not depend on quantum computers. |
| high | `src/java/LegacyCryptoService.java` | 32 | SHA-1 | Replace with SHA-256 or SHA-3, or with Argon2 or bcrypt if it hashes passwords. This hash is broken today by practical collision attacks, so the risk does not depend on quantum computers. |
| high | `src/java/LegacyCryptoService.java` | 38 | RSA | Migrate to ML-KEM for key exchange, ML-DSA for signatures. |
| high | `src/python/legacy_auth.py` | 11 | MD5 | Replace with SHA-256 or SHA-3, or with Argon2 or bcrypt if it hashes passwords. This hash is broken today by practical collision attacks, so the risk does not depend on quantum computers. |
| high | `src/python/legacy_auth.py` | 26 | ECC | HIGH PRIORITY: Plan migration within 6-12 months. Migrate to ML-DSA for signatures, ML-KEM for key agreement. Reasoning: ECC will be broken by large-scale quantum computers; Digital signatures are critical for authentication and integrity; Production system requires careful migration planning; Strong classical curve but quantum-vulnerable. Consider hybrid approach for production transition to minimize downtime. Quantum computers capable of breaking this algorithm may emerge within 10-15 years. |
| high | `src/python/legacy_auth.py` | 31 | RSA | HIGH PRIORITY: Plan migration within 6-12 months. Migrate to ML-KEM for key exchange, ML-DSA for signatures. Reasoning: RSA-4096 is secure against classical attacks but vulnerable to quantum computers; Digital signatures are critical for authentication and integrity; Production system requires careful migration planning; Strong classical security but still quantum-vulnerable. Consider hybrid approach for production transition to minimize downtime. Quantum computers capable of breaking this… |
| high | `src/terraform/kms_weak.tf` | 3 | RSA | KMS key aws_kms_key.weak_key uses RSA_2048. RSA_2048 is quantum-vulnerable at every key size and curve. CNSA 2.0 replaces RSA and elliptic-curve keys with ML-DSA-87 for signatures and ML-KEM-1024 for key establishment. |
| high | `src/terraform/kms_weak.tf` | 9 | RSA | KMS key aws_kms_key.compliant_key uses RSA_4096. RSA_4096 is quantum-vulnerable at every key size and curve. CNSA 2.0 replaces RSA and elliptic-curve keys with ML-DSA-87 for signatures and ML-KEM-1024 for key establishment. |
| high | `src/terraform/kms_weak.tf` | 15 | RSA | TLS private key uses RSA-2048. RSA-2048 is quantum-vulnerable at every key size and curve. CNSA 2.0 replaces RSA and elliptic-curve keys with ML-DSA-87 for signatures and ML-KEM-1024 for key establishment. |
| high | `src/terraform/kms_weak.tf` | 20 | ECC | TLS private key uses ECDSA P-256. ECDSA P-256 is quantum-vulnerable at every key size and curve. CNSA 2.0 replaces RSA and elliptic-curve keys with ML-DSA-87 for signatures and ML-KEM-1024 for key establishment. |
| high | `src/terraform/kms_weak.tf` | 26 | TLS | SSL policy ELBSecurityPolicy-2016-08 allows deprecated TLS versions. Use TLS 1.3 only, with a hybrid post-quantum key exchange such as X25519MLKEM768 (X25519 combined with ML-KEM) where both ends support it. TLS 1.2 and older lack the post-quantum key exchange groups, and TLS 1.1 and older are broken today. |
| high | `src/terraform/kms_weak.tf` | 34 | RSA | ACM certificate uses RSA_2048. RSA_2048 is quantum-vulnerable at every key size and curve. CNSA 2.0 replaces RSA and elliptic-curve keys with ML-DSA-87 for signatures and ML-KEM-1024 for key establishment. |
| high | `src/terraform/kms_weak.tf` | 41 | TLS | CloudFront minimum TLS version is 1.1. CNSA 2.0 requires TLS 1.3. |
| low | `src/python/legacy_auth.py` | 16 | HMAC | This HMAC uses SHA-1. As an HMAC it is not broken today, but move to HMAC-SHA-256 when you next touch it. |
| low | `src/terraform/kms_weak.tf` | 48 | TLS | This resource uploads a certificate that is defined elsewhere in your configuration: no certificate is on this line and the certificate is stored elsewhere, so check its key algorithm and expiry where it is issued. |
| informational | `src/go/crypto_legacy.go` | 48 | HMAC | HMAC is quantum-resistant. No post-quantum migration is needed. |
| informational | `src/java/LegacyCryptoService.java` | 1 | UNKNOWN | BouncyCastle provider is registered. Audit downstream getInstance() calls — BC supports both vulnerable (RSA/EC) and PQC (ML-KEM/ML-DSA via bcprov-pqc) algorithms. |
| informational | `src/java/LegacyCryptoService.java` | 57 | HMAC | JWT HS256 = HMAC + SHA-256. Symmetric MAC, quantum-safe under Grover at typical key sizes. |
| informational | `src/java/LegacyCryptoService.java` | 63 | HMAC | HMAC is quantum-resistant. No post-quantum migration is needed. |

Each entry's full recommendation is in the JSON report. Run `../reproduce.sh` to check this result against the pinned scanner yourself.
