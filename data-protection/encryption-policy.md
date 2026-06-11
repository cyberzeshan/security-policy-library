# Encryption Policy

| Field | Value |
|:---|:---|
| Policy ID | DP-ENC-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.24 · NIST CSF 2.0 PR.DS-01 · CIS Controls v8 Ctrl.3.11 |

---

## 1. Purpose

This policy defines [ORGANIZATION]'s requirements for the use of cryptographic controls to protect the confidentiality and integrity of information at rest, in transit, and in processing. It specifies approved algorithms, key lengths, and key management practices.

---

## 2. Scope

Applies to all systems, applications, and processes that handle Confidential or Restricted data, and to all personnel responsible for implementing, managing, or using cryptographic controls.

---

## 3. Encryption Requirements by Context

### 3.1 Data at Rest

| Data Classification | Encryption Requirement |
|:---|:---|
| Restricted | Mandatory — AES-256 or equivalent |
| Confidential | Mandatory — AES-256 or equivalent |
| Internal | Recommended — apply where feasible |
| Public | Not required |

**Applies to:** Databases, file systems, object storage, backup media, endpoints, removable media.

### 3.2 Data in Transit

| Data Classification | Encryption Requirement |
|:---|:---|
| Restricted | Mandatory — TLS 1.2 minimum; TLS 1.3 preferred |
| Confidential | Mandatory — TLS 1.2 minimum; TLS 1.3 preferred |
| Internal | Mandatory for external transmission; recommended internally |
| Public | Recommended (HTTPS) |

**Applies to:** API calls, web applications, email (where containing Confidential/Restricted data), file transfers, database connections, VPN tunnels.

---

## 4. Approved Cryptographic Standards

### Symmetric Encryption

| Algorithm | Key Length | Status |
|:---|:---:|:---:|
| AES-GCM | 256-bit | ✅ Approved — Preferred |
| AES-CBC | 256-bit | ✅ Approved |
| AES-CBC | 128-bit | ⚠️ Acceptable — legacy only |
| 3DES | Any | ❌ Prohibited |
| DES | Any | ❌ Prohibited |
| RC4 | Any | ❌ Prohibited |

### Asymmetric Encryption / Key Exchange

| Algorithm | Key Length | Status |
|:---|:---:|:---:|
| RSA-OAEP | 4096-bit | ✅ Approved — Preferred |
| RSA-OAEP | 2048-bit | ✅ Approved |
| RSA-OAEP | < 2048-bit | ❌ Prohibited |
| ECDH (P-384 or P-256) | 384-bit / 256-bit | ✅ Approved — Preferred for new systems |
| Diffie-Hellman | < 2048-bit | ❌ Prohibited |

### Digital Signatures

| Algorithm | Key Length | Status |
|:---|:---:|:---:|
| ECDSA (P-384) | 384-bit | ✅ Approved — Preferred |
| RSA-PSS | 4096-bit | ✅ Approved |
| RSA-PKCS#1 v1.5 | 2048-bit | ⚠️ Acceptable — legacy only |
| SHA-1 signatures | Any | ❌ Prohibited |
| MD5 signatures | Any | ❌ Prohibited |

### Hashing

| Algorithm | Status | Use |
|:---|:---:|:---|
| SHA-256 | ✅ Approved | General hashing, integrity verification |
| SHA-384 / SHA-512 | ✅ Approved — Preferred | High-assurance use cases |
| SHA-3 | ✅ Approved | New designs |
| SHA-1 | ❌ Prohibited | Replaced by SHA-256+ |
| MD5 | ❌ Prohibited | No cryptographic use |

### Password Hashing

| Algorithm | Status |
|:---|:---:|
| bcrypt (cost ≥ 12) | ✅ Approved — Preferred |
| Argon2id | ✅ Approved — Preferred |
| scrypt | ✅ Approved |
| PBKDF2-SHA256 (≥ 600,000 iterations) | ✅ Approved |
| SHA-256/512 without salt | ❌ Prohibited |
| MD5 | ❌ Prohibited |

### TLS Configuration

| Parameter | Requirement |
|:---|:---|
| Minimum TLS version | TLS 1.2 |
| Preferred TLS version | TLS 1.3 |
| SSL 3.0, TLS 1.0, TLS 1.1 | Prohibited — disable on all endpoints |
| Cipher suites | Only forward-secrecy suites (ECDHE, DHE key exchange) |
| HSTS | Mandatory for all HTTPS web services |
| Certificate authority | Trusted public CA or internal PKI |
| Certificate key length | RSA 2048-bit minimum; 4096-bit or ECDSA P-256/P-384 preferred |
| Certificate validity | Maximum 398 days for public-facing certificates |

---

## 5. Key Management

### 5.1 Key Generation

- Keys must be generated using a cryptographically secure random number generator (CSPRNG)
- Keys must be generated within a Hardware Security Module (HSM) or approved secrets management solution where feasible
- Key length must meet or exceed the standards in Section 4

### 5.2 Key Storage

- Encryption keys must not be stored in plaintext alongside the data they protect
- Keys must be stored in the approved key management system / secrets manager (AWS KMS, HashiCorp Vault, Azure Key Vault, or equivalent HSM)
- Private keys must never be stored in source code, configuration files, email, or ticketing systems

### 5.3 Key Distribution

- Keys must be transmitted only via encrypted channels
- Key material must not be emailed or shared via chat
- Key escrow or key backup must be maintained for business continuity purposes

### 5.4 Key Rotation

| Key Type | Rotation Frequency |
|:---|:---:|
| Data encryption keys (DEK) | Annual minimum; immediately on suspected compromise |
| Key encryption keys (KEK) | Every 2 years; immediately on suspected compromise |
| TLS/SSL certificates | Before expiry (≤ 398 days); immediately on compromise |
| Signing keys (JWT, API) | Every 90 days; immediately on compromise |
| Privileged account credentials | Every 90 days via PAM |

### 5.5 Key Revocation

Keys must be revoked immediately when:
- Compromise is suspected or confirmed
- The individual or system the key is associated with is decommissioned
- The key algorithm is deprecated

Revoked keys must be recorded and never reused.

### 5.6 Key Destruction

Keys no longer required must be destroyed using approved secure deletion. Records of destruction are maintained.

---

## 6. Prohibited Practices

- Using deprecated or prohibited algorithms (see Section 4)
- Storing private keys or symmetric keys in plaintext
- Hardcoding cryptographic keys in source code
- Using the same key for both encryption and signing
- Self-signed certificates for production internet-facing services
- Disabling certificate validation in code (e.g., `verify=False` in Python requests)

---

## 7. Exceptions

Exceptions require CISO approval via the Security Exception Policy (GOV-EXC-001). Technical constraints (e.g., legacy system compatibility) must be documented with compensating controls and a remediation timeline.

---

## 8. Policy Review

Annual review, or following changes to NIST/ENISA cryptographic guidance, significant cryptographic incidents, or adoption of new encryption technologies.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
