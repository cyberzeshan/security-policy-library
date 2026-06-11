# Password and Authentication Policy

| Field | Value |
|:---|:---|
| Policy ID | AC-PWD-001 |
| Version | 3.1 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.17 · NIST CSF 2.0 PR.AA-01 · CIS Controls v8 Ctrl.5.2 |

---

## 1. Purpose

This policy establishes requirements for passwords, passphrases, and multi-factor authentication to ensure that access to [ORGANIZATION]'s systems is protected by strong, effectively managed credentials.

This policy aligns with NIST SP 800-63B Digital Identity Guidelines.

---

## 2. Scope

Applies to all accounts — user accounts, service accounts, system accounts, and privileged accounts — on all [ORGANIZATION] systems and third-party services used for organizational purposes.

---

## 3. Password Requirements

### 3.1 Standard User Accounts

| Requirement | Standard |
|:---|:---|
| Minimum length | 14 characters |
| Character complexity | Not required if length ≥ 14 (per NIST 800-63B) |
| Maximum length | At least 64 characters (do not cap short) |
| Prohibited passwords | Common passwords, dictionary words, username, [ORGANIZATION] name, previous 12 passwords |
| Password expiry | **No mandatory periodic rotation** unless compromise is suspected (per NIST guidance) |
| Rotation on suspected compromise | Immediate — same day |
| Failed login lockout | Account locked after 10 consecutive failures; unlock after 30 min or by admin |

### 3.2 Privileged Accounts

| Requirement | Standard |
|:---|:---|
| Minimum length | 20 characters (system-generated preferred) |
| Rotation | Every 90 days or after every privileged session (via PAM) |
| Storage | PAM solution vault only — never in spreadsheets, email, or personal managers |
| Reuse | No reuse of last 12 passwords |

### 3.3 Service Accounts

| Requirement | Standard |
|:---|:---|
| Minimum length | 24 characters (system-generated) |
| Rotation | Every 90 days via secrets management solution |
| Storage | Approved secrets manager (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) only |

---

## 4. Password Prohibitions

Users **SHALL NOT**:
- Share passwords with anyone, including colleagues, IT support, or managers
- Use the same password across multiple systems
- Write passwords down in plaintext or store in unsecured documents
- Use personal information (name, birthdate, phone number) in passwords
- Transmit passwords via email, chat, or any unencrypted channel
- Reuse a password that was previously compromised

---

## 5. Password Manager

[ORGANIZATION] provides an approved enterprise password manager for all employees. Users **SHALL**:
- Use the organization's approved password manager to generate and store unique passwords for each system
- Protect the password manager master password with MFA
- Not use personal or unapproved password managers for organizational credentials

---

## 6. Multi-Factor Authentication (MFA)

MFA is required for all systems. The required MFA type varies by system risk level:

| System Type | Minimum MFA Type |
|:---|:---|
| All organizational accounts | Any MFA (authenticator app preferred) |
| Remote access (VPN / ZTNA) | Authenticator app (TOTP) or above |
| Email and productivity suite | Authenticator app (TOTP) or above |
| Financial systems | Authenticator app (TOTP) or above |
| Privileged accounts | Phishing-resistant MFA (FIDO2 / passkey / hardware key) |
| Cloud root / owner accounts | Phishing-resistant MFA + hardware key |

**MFA Method Hierarchy (strongest to weakest):**
1. FIDO2 / Passkey / Hardware security key (preferred for privileged)
2. Authenticator app TOTP (Google Authenticator, Microsoft Authenticator, Authy)
3. Push notification (e.g., Duo Push)
4. SMS/voice OTP (permitted only where no alternative exists)

SMS/voice OTP is discouraged due to SIM-swapping risk and should be replaced wherever possible.

---

## 7. Account Lockout and Recovery

- **Lockout threshold:** 10 consecutive failed attempts
- **Lockout duration:** 30 minutes automatic unlock, or immediate unlock by IT
- **Password reset:** Via self-service portal with identity verification (security questions + email/SMS OTP) or IT helpdesk with identity verification
- IT support will **never** ask for a user's current password during a support interaction

---

## 8. Initial and Temporary Passwords

- Initial or temporary passwords must be set to a one-time-use value that forces change at first login
- Temporary passwords must be communicated via a separate, secure channel from the username
- Temporary passwords must expire if not used within 24 hours

---

## 9. Credential Monitoring

[ORGANIZATION] monitors for compromised credentials using services such as HaveIBeenPwned, dark web monitoring, and credential stuffing detection. If a credential is found in a breach dataset:
- The user is notified and forced to reset their password immediately
- Security investigates for signs of unauthorized access

---

## 10. Violations

Sharing, reusing, or storing passwords in violation of this policy is a disciplinary matter under the Acceptable Use Policy (GOV-AUP-001). Intentional credential compromise or sharing with malicious intent may result in termination and criminal referral.

---

## 11. Policy Review

Annual review, or following changes to NIST 800-63B guidance, significant credential-related incidents, or new authentication technology adoption.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
