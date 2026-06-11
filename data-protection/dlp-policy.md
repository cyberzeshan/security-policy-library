# Data Loss Prevention (DLP) Policy

| Field | Value |
|:---|:---|
| Policy ID | DP-DLP-001 |
| Version | 1.2 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.12 · NIST CSF 2.0 PR.DS-05 · CIS Controls v8 Ctrl.3 |

---

## 1. Purpose

This policy establishes requirements for preventing the unauthorized transmission, exfiltration, or exposure of sensitive data from [ORGANIZATION]'s systems and networks. Data loss events — whether accidental or malicious — cause regulatory penalties, reputational harm, and loss of customer trust.

---

## 2. Scope

Applies to all systems, endpoints, email, cloud services, and network channels through which [ORGANIZATION] data is processed or transmitted, and to all personnel with access to Confidential or Restricted data.

---

## 3. DLP Program Components

The DLP program consists of four layers:

| Layer | Description |
|:---|:---|
| **Endpoint DLP** | Agents on managed endpoints monitor and control data transfers (USB, print, clipboard, email client) |
| **Network DLP** | Inline inspection of network traffic leaving the corporate network |
| **Cloud DLP** | API-based monitoring of data in SaaS platforms and cloud storage (Google Drive, OneDrive, S3) |
| **Email DLP** | Inspection of outbound email and attachments for sensitive data patterns |

---

## 4. Data in Scope for DLP Controls

DLP policies apply to the following data types at minimum:

| Data Type | Classification | Detection Method |
|:---|:---:|:---|
| Social Security Numbers (SSN) | Restricted | Regex pattern |
| Payment card numbers (PAN) | Restricted | Luhn algorithm + regex |
| Protected Health Information (PHI) | Restricted | HIPAA-specific patterns |
| Passport / national ID numbers | Restricted | Regex pattern |
| Bank account / routing numbers | Restricted | Regex pattern |
| Passwords and API keys | Restricted | Pattern + entropy analysis |
| Customer PII (name + email + phone combined) | Confidential | Compound pattern |
| Source code (classified repos) | Confidential | File type + fingerprint |
| Financial forecasts / M&A data | Confidential | Document fingerprinting |

---

## 5. DLP Rules and Actions

### 5.1 Rule Severity and Default Actions

| Severity | Trigger | Default Action |
|:---|:---|:---|
| **Critical** | Restricted data leaving the network to an unapproved destination | Block + Alert SOC + Notify manager |
| **High** | Confidential data sent to personal email, unapproved cloud, or external USB | Block + Alert SOC |
| **Medium** | Confidential data sent externally without encryption | Warn user + Log + Alert |
| **Low** | Internal data sent externally | Log + Notify user |

### 5.2 Prohibited Actions (Always Blocked)

- Uploading Restricted data to personal cloud services (Dropbox, personal Google Drive, iCloud)
- Sending Restricted data via personal email
- Copying Restricted data to unapproved USB or removable media
- Printing Restricted data without documented approval
- Transmitting unencrypted Restricted data over the internet

### 5.3 User Overrides

Users may override DLP **Medium** alerts if they provide a business justification logged in the DLP system. Overrides are reviewed by the SOC weekly. Patterns of unjustified overrides trigger investigation.

Users **cannot** override **Critical** or **High** blocks. Blocked transactions require Security review and approval before proceeding.

---

## 6. Monitoring and Response

- SOC reviews all Critical and High DLP alerts within **4 hours**
- DLP alert trends are reviewed by the CISO monthly
- Three or more High-severity DLP violations by the same user within 30 days triggers a formal investigation
- DLP logs are retained for a minimum of **12 months**
- DLP events involving Restricted data are treated as potential security incidents per the Incident Response Policy (IR-POL-001)

---

## 7. Authorized Data Transfers

The following outbound transfers are authorized and may be configured as DLP exceptions:

| Transfer Type | Authorization Required |
|:---|:---|
| Sending Confidential data to a vendor with an active DPA | Data Owner approval |
| Transferring Restricted data for a business process (e.g., payment processor) | CISO pre-approval + documented exception |
| Bulk data export for analytics / reporting | Data Owner + CISO approval; must be anonymized where possible |

Authorized exceptions are configured in the DLP tool by the Security team — users do not self-configure exceptions.

---

## 8. Employee Awareness

All employees handling Confidential or Restricted data must complete DLP-specific training as part of the annual security awareness program (GOV-SAT-001), including:
- Recognizing DLP alert messages and their meaning
- The override request process
- Consequences of unauthorized data transfers

---

## 9. Third-Party DLP Obligations

Vendors handling Confidential or Restricted data must demonstrate equivalent DLP controls as part of the vendor assessment process (VND-VSA-001).

---

## 10. Violations

Deliberate circumvention of DLP controls is a critical policy violation subject to immediate investigation, suspension of access, and disciplinary action up to termination. Incidents involving intentional data exfiltration may be referred to law enforcement.

---

## 11. Exceptions

Exceptions to DLP policies require CISO approval via the Security Exception Policy (GOV-EXC-001) and must include compensating controls and a defined expiry.

---

## 12. Policy Review

Annual review, or following a data loss incident, changes to DLP tooling, or new categories of sensitive data.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
