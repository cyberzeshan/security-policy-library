# Data Handling and Retention Policy

| Field | Value |
|:---|:---|
| Policy ID | DP-DHR-001 |
| Version | 2.1 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / Data Protection Officer (DPO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.33 · NIST CSF 2.0 PR.DS · CIS Controls v8 Ctrl.3 |

---

## 1. Purpose

This policy defines how [ORGANIZATION] data is handled throughout its lifecycle — from creation to secure disposal — and establishes retention schedules to meet legal, regulatory, and business requirements. Proper data handling prevents unauthorized exposure; proper retention prevents data hoarding and ensures timely disposal.

---

## 2. Scope

Applies to all data in all formats (electronic, physical, verbal) across all storage media and locations, and to all personnel who create, process, store, or dispose of organizational data.

---

## 3. Data Handling Requirements by Classification

### Public

- Store in any approved system
- No special transmission controls
- Dispose of when no longer needed — no special method required

### Internal

- Store in approved organizational systems only (not personal drives, unapproved cloud)
- Transmit via corporate email or approved collaboration tools
- Dispose of: electronic — delete; physical — cross-cut shred

### Confidential

- Store in approved systems with access controls and encryption at rest
- Transmit only via encrypted channels (HTTPS, TLS, corporate VPN)
- Do not transmit via personal email, personal cloud, or unapproved file sharing
- Physical documents: store in locked storage; dispose via witnessed cross-cut shredding
- Electronic media: secure wipe or encryption before disposal or repurposing

### Restricted

- Store only in approved, highly controlled systems with logging enabled
- Encrypt at rest (AES-256 minimum) and in transit (TLS 1.2+)
- Transmission outside the organization requires additional approval and end-to-end encryption
- Physical documents: store in locked safes; dispose via witnessed shredding with certificate of destruction
- Electronic media: cryptographic erasure or physical destruction with certificate; no recycling or donation

---

## 4. Data Storage Requirements

| Requirement | Standard |
|:---|:---|
| Cloud storage | Only approved cloud platforms with organizational access controls |
| Personal devices | Restricted data — prohibited; Confidential — only on managed devices with encryption |
| Removable media (USB, external drives) | Confidential/Restricted — prohibited unless encrypted and approved; USB drives require IT approval |
| Backups | Encrypted; stored in geographically separate location; access-controlled |
| Email | Not a long-term storage system; do not use email for archival of Confidential/Restricted data |

---

## 5. Data Retention Schedule

| Data Category | Retention Period | Basis |
|:---|:---:|:---|
| Customer contracts and agreements | 7 years after contract end | Legal / contractual |
| Customer personal data (active relationship) | Duration of relationship + 3 years | GDPR / CCPA |
| Customer personal data (marketing) | Until consent withdrawn | GDPR consent basis |
| Employee records (HR) | 7 years after termination | Employment law |
| Payroll records | 7 years | Tax / employment law |
| Financial records | 7 years | Tax / audit requirements |
| Security audit logs | 12 months online; 3 years archived | Security / compliance |
| Incident response records | 5 years | Regulatory / insurance |
| Security policies and procedures | Current version + 5 previous versions | Audit |
| Backup data | Per system RTO/RPO requirements | Business continuity |
| Legal hold data | Indefinite until hold released | Legal directive |

**Data that has reached its retention period must be deleted or destroyed in accordance with Section 6.**

**Legal Holds:** If data is subject to litigation, investigation, or regulatory inquiry, routine retention schedules are suspended. Legal counsel issues legal hold notices; IT must preserve all relevant data regardless of scheduled deletion.

---

## 6. Secure Data Disposal

### Electronic Data

| Media Type | Disposal Method |
|:---|:---|
| Hard drives (HDD) | DoD 5220.22-M overwrite (3-pass) or physical destruction |
| Solid-state drives (SSD) | Cryptographic erasure (AES encrypt then delete key) or physical destruction |
| Cloud storage | Platform deletion + confirmation; verify data is removed from backups within retention window |
| Magnetic tape | Degaussing + physical destruction |
| Mobile devices | Factory reset + MDM wipe confirmation |

### Physical Data

| Material | Disposal Method |
|:---|:---|
| Paper (Internal/Confidential) | Cross-cut shredding |
| Paper (Restricted) | Witnessed cross-cut shredding with certificate |
| CDs / DVDs / USBs | Physical destruction |

**Certificate of Destruction:** Required for Restricted data disposal and for any third-party disposal vendor. Certificates are retained for [3 years].

---

## 7. Third-Party Data Handling

When organizational data is processed by or shared with third parties:
- A Data Processing Agreement (DPA) or equivalent contractual terms must define the third party's handling obligations
- Third parties must handle Confidential and Restricted data per requirements equivalent to this policy
- Upon contract termination, third parties must return or destroy organizational data within [30 days] and provide written confirmation

---

## 8. Data Minimization

[ORGANIZATION] shall collect and retain only the minimum data necessary for the identified, lawful purpose. Periodic data audits shall identify data that:
- Is no longer required for the original purpose
- Exceeds the retention period
- Was collected without a clear legal basis (for personal data)

Such data shall be deleted or anonymized.

---

## 9. Violations

Improper handling, unauthorized disclosure, or improper disposal of Confidential or Restricted data is a security incident subject to reporting, investigation, and disciplinary action.

---

## 10. Policy Review

Annual review, or following regulatory changes, significant data incidents, or changes to business data types.

---

*Policy Owner: CISO / DPO | Approved by: [Executive Sponsor] | Classification: Internal*
