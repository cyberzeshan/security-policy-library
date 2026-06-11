# Privileged Access Management Policy

| Field | Value |
|:---|:---|
| Policy ID | AC-PAM-001 |
| Version | 2.1 |
| Classification | Confidential |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.18 · NIST CSF 2.0 PR.AA-05 · CIS Controls v8 Ctrl.5.4 |

---

## 1. Purpose

Privileged accounts have elevated access to critical systems and data. Their compromise represents one of the highest-impact risks in any organization. This policy establishes controls to ensure privileged access is granted sparingly, managed rigorously, and monitored continuously.

---

## 2. Scope

Applies to all privileged accounts across all environments, including:
- Domain admins, local admins, root accounts
- Database admins (DBAs) with full schema or data access
- Cloud IAM accounts with admin or owner roles
- Network device admins (routers, firewalls, switches)
- Security tool admins (SIEM, EDR, PAM, CSPM)
- Application service accounts with elevated permissions
- CI/CD pipeline accounts with production access

---

## 3. Definitions

| Term | Definition |
|:---|:---|
| **Privileged Account** | Any account with elevated permissions beyond standard user access |
| **PAM Solution** | Privileged Access Management tool used to vault, manage, and audit privileged credentials |
| **Just-in-Time (JIT) Access** | Temporary privilege elevation granted only for the duration of a specific task |
| **Privileged Session** | Any session conducted with privileged credentials |

---

## 4. Privileged Account Requirements

### 4.1 Account Justification and Approval

- All privileged accounts require documented justification and CISO approval before creation
- Privileged accounts must be tied to a named individual — no generic privileged accounts (e.g., "admin", "root") unless technically unavoidable
- Generic privileged accounts must be managed exclusively through the PAM solution and never used for interactive sessions without session recording

### 4.2 Separation of Standard and Privileged Accounts

- Users with privileged access must use a **separate, dedicated privileged account** for administrative tasks
- Privileged accounts must not be used for email, web browsing, or general productivity tasks
- Users must log in to their standard account for day-to-day work and escalate only when necessary

### 4.3 Just-in-Time (JIT) Access

- Where technically feasible, privileged access shall be granted just-in-time (temporary elevation for defined tasks) rather than persistent
- JIT sessions must be requested through the PAM solution, approved by a manager or security lead, and have a defined expiry (maximum 8 hours)

### 4.4 Privileged Access Management (PAM) Solution

All privileged credentials must be:
- Vaulted in the approved PAM solution (no credentials stored in spreadsheets, email, or personal password managers)
- Rotated automatically after every privileged session where technically feasible
- Rotated at minimum every 90 days
- Subject to automated session recording for all interactive privileged sessions

---

## 5. Authentication Requirements

| Account Type | Minimum Authentication |
|:---|:---|
| All privileged accounts | Phishing-resistant MFA (FIDO2, hardware key, passkey) |
| Cloud root/owner accounts | Phishing-resistant MFA + hardware key |
| Emergency / break-glass accounts | Dual-person authorization + full session recording |

Passwords or SSH keys for privileged accounts must meet the following minimums:
- Length: 20+ characters (system-generated preferred)
- Rotation: every 90 days or after every use (JIT)
- No reuse of last 12 passwords
- Never shared between systems

---

## 6. Privileged Access Reviews

| Review | Frequency | Owner |
|:---|:---:|:---|
| Full privileged account inventory | Monthly | IAM Team |
| Active privileged user justification review | Monthly | CISO |
| Dormant privileged account check (>7 days inactive) | Weekly | IAM Team |
| Cloud IAM overprivilege review | Monthly | Cloud SecEng |
| Emergency / break-glass account integrity check | Monthly | CISO |

Any privileged account that cannot be re-justified must be disabled within 24 hours.

---

## 7. Session Monitoring and Logging

All privileged sessions must be:
- Recorded via the PAM solution (keystroke logging + screen recording)
- Logged with user identity, timestamp, commands executed, and resources accessed
- Retained for a minimum of [12 months] in tamper-evident storage
- Reviewed by the SOC on a risk-based sampling basis (all suspicious sessions reviewed within 24 hours)

---

## 8. Emergency (Break-Glass) Access

Break-glass accounts are for genuine emergencies only when normal PAM-gated access is unavailable.

Requirements:
- Break-glass accounts are vaulted in the PAM solution with credentials accessible only to the CISO and one designated deputy
- Use of a break-glass account requires dual authorization (two senior personnel)
- Every use is auto-alerted to the CISO and Security team
- Post-use review is mandatory within 24 hours
- Credentials are rotated immediately after use

---

## 9. Vendor and Third-Party Privileged Access

- Vendors requiring privileged access must use the organization's PAM solution (no direct credential sharing)
- All vendor privileged sessions are subject to session recording
- Vendor privileged access is time-limited to the engagement period and revoked immediately upon completion
- Vendors must not transfer privileged credentials to sub-contractors without explicit approval

---

## 10. Violations

Unauthorized use or sharing of privileged credentials is a critical security violation. Consequences include immediate account suspension, formal investigation, and disciplinary action up to termination. Criminal referral may apply in cases of deliberate misuse.

---

## 11. Exceptions

No exceptions are permitted to the MFA requirement for privileged accounts. All other exceptions require CISO approval via the Security Exception Policy (GOV-EXC-001).

---

## 12. Policy Review

Annual review, or following any privileged access incident, PAM tool change, or significant infrastructure change.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Confidential*
