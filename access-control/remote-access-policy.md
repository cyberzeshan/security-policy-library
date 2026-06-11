# Remote Access Policy

| Field | Value |
|:---|:---|
| Policy ID | AC-RA-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.6.7 · NIST CSF 2.0 PR.AA-05 · CIS Controls v8 Ctrl.12 |

---

## 1. Purpose

This policy establishes requirements for secure remote access to [ORGANIZATION]'s information systems and networks. Remote access introduces significant risks if not properly controlled; this policy ensures that remote connections are authenticated, encrypted, and monitored.

---

## 2. Scope

Applies to all forms of remote access to [ORGANIZATION] systems, including:
- Employees working from home, hotels, co-working spaces, or other remote locations
- Contractors and vendors connecting to organizational systems
- Access via personal devices (BYOD) to corporate resources
- Out-of-band administrative access to servers and infrastructure

---

## 3. Approved Remote Access Methods

Only the following remote access methods are authorized:

| Method | Use Case | MFA Required |
|:---|:---|:---:|
| Corporate VPN | General remote access to internal resources | Yes |
| Zero Trust Network Access (ZTNA) | Granular application-level access | Yes |
| Jump server / Bastion host | Administrative access to servers | Yes + PAM |
| Approved SaaS / cloud apps (via SSO) | Productivity tools (email, docs, etc.) | Yes |

Direct RDP, SSH, or database connections from the internet without traversing an approved access gateway are **prohibited**.

---

## 4. Device Requirements

### 4.1 Corporate-Managed Devices (Preferred)

Corporate devices used for remote access must:
- Be enrolled in the organization's MDM solution
- Have EDR agent installed and active
- Have full disk encryption enabled (BitLocker / FileVault)
- Have current OS and application patches applied
- Have VPN client configured and enforced for non-SaaS access

### 4.2 Personal Devices (BYOD)

Personal devices are permitted only where explicitly approved. BYOD devices must:
- Meet minimum security posture requirements (OS version, screen lock, disk encryption)
- Access organizational resources only through approved thin-client, VDI, or browser-based access — not through local data sync
- Comply with the Acceptable Use Policy (GOV-AUP-001)
- Be subject to remote wipe of organizational data upon termination or device loss

---

## 5. Authentication Requirements

- All remote access requires MFA — no exceptions
- Preferred MFA: FIDO2/passkey, authenticator app (TOTP)
- SMS-based MFA is permitted only where no alternative is feasible
- Remote access credentials must comply with the Password Policy (AC-PWD-001)
- Session timeout: remote sessions must auto-terminate after [30 minutes] of inactivity

---

## 6. Network Security Requirements

Users connecting remotely must:
- Use the corporate VPN or ZTNA solution for access to internal resources
- Ensure their home network uses WPA2 or WPA3 encryption
- Not use public Wi-Fi for accessing organizational systems without VPN enabled
- Not use split tunneling to route traffic around security controls unless explicitly approved

---

## 7. Data Handling During Remote Access

- Organizational data must not be stored locally on unapproved or personal devices
- Screen sharing during video calls must be limited to necessary content only
- Users must ensure physical privacy when working on sensitive information in public or shared spaces
- Printing of Confidential or Restricted data from remote locations requires documented approval

---

## 8. Vendor and Third-Party Remote Access

- Vendor remote access must be provisioned through the standard access request process (AC-POL-001)
- Vendor sessions accessing production or privileged systems must be conducted via the PAM solution with session recording
- Vendor remote access must have a defined expiry date
- Vendor remote access is monitored and subject to termination at any time by [ORGANIZATION]

---

## 9. Logging and Monitoring

All remote access sessions shall be logged, including:
- User identity and device
- Source IP and location (where available)
- Session start and end time
- Systems and resources accessed

Anomalous remote access (off-hours, unusual locations, high data volumes) is flagged for SOC review. Users are not notified when monitoring detects anomalies.

---

## 10. Violations

Unauthorized remote access methods (e.g., establishing personal tunnels, using unauthorized VPNs) constitute a policy violation subject to disciplinary action under the Acceptable Use Policy (GOV-AUP-001).

---

## 11. Exceptions

Exceptions require CISO approval via the Security Exception Policy (GOV-EXC-001). No exception to the MFA requirement for remote access is permitted.

---

## 12. Policy Review

Annual review, or following significant changes to the remote work environment, access technology, or security incidents involving remote access.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
