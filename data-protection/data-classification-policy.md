# Data Classification Policy

| Field | Value |
|:---|:---|
| Policy ID | DP-CLS-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / Data Protection Officer (DPO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.12 · NIST CSF 2.0 ID.AM-07 · CIS Controls v8 Ctrl.3 |

---

## 1. Purpose

This policy establishes a consistent data classification framework that enables [ORGANIZATION] to identify, label, and protect information assets proportionate to their sensitivity and business value. Proper classification is the foundation of all data protection, handling, and access control decisions.

---

## 2. Scope

Applies to all data created, received, stored, processed, or transmitted by [ORGANIZATION] — regardless of format (electronic, paper, verbal) or location (on-premises, cloud, endpoint, third-party).

---

## 3. Classification Tiers

### Tier 1: Public

**Definition:** Information that has been approved for public release and whose unauthorized disclosure poses no harm to [ORGANIZATION] or individuals.

**Examples:** Marketing materials, published press releases, public product documentation, open-source code, public job postings

**Handling:** No special restrictions. Standard care to ensure accuracy and brand integrity.

---

### Tier 2: Internal

**Definition:** Information intended for use within [ORGANIZATION] that is not approved for external release but whose unauthorized disclosure would cause limited harm.

**Examples:** Internal procedures, meeting notes, general business communications, non-sensitive HR communications, org charts

**Handling:**
- Not shared externally without management approval
- Transmitted only via corporate systems
- Physical documents disposed of in cross-cut shredding bins

---

### Tier 3: Confidential

**Definition:** Sensitive business information whose unauthorized disclosure would cause significant harm to [ORGANIZATION], employees, customers, or partners.

**Examples:** Customer PII, employee personal data, financial forecasts, contracts, source code, audit reports, security assessments, business strategies

**Handling:**
- Encrypted at rest and in transit
- Shared externally only under NDA or DPA
- Access restricted to personnel with a business need
- Physical documents stored in locked containers; shredded when no longer needed
- Not transmitted via personal email or unauthorized cloud services
- Labeled "Confidential" on documents and emails

---

### Tier 4: Restricted

**Definition:** The most sensitive information whose unauthorized disclosure would cause severe harm — including regulatory penalties, significant financial loss, personal safety risk, or irreparable reputational damage.

**Examples:** Credentials and cryptographic keys, cardholder data (PAN), protected health information (PHI), regulated financial data, personal data of minors, government classified data, M&A target information

**Handling:**
- Encrypted with strong encryption (AES-256 or equivalent) at rest and in transit
- Access strictly limited to named, authorized individuals — no role-based broad access
- Access subject to logging and audit
- Not processed on unmanaged or personal devices
- Physical documents stored in locked safes; destruction requires witnessed cross-cut shredding
- Transmission requires additional controls (end-to-end encryption, secure file transfer)
- Labeled "Restricted" on all documents, emails, and system records

---

## 4. Classification Summary Table

| Tier | Label | Examples | Encryption Required | External Sharing | Access Control |
|:---:|:---:|:---|:---:|:---:|:---:|
| 1 | Public | Press releases, marketing | No | Freely | Open |
| 2 | Internal | Procedures, general comms | Recommended | Approval required | All staff |
| 3 | Confidential | Customer PII, contracts | Yes | NDA/DPA required | Need-to-know |
| 4 | Restricted | PAN, PHI, credentials, keys | Mandatory | Exceptional; legal review | Named individuals only |

---

## 5. Data Owner Responsibilities

Every data asset must have a designated **Data Owner** — typically the business unit head or system owner — who is responsible for:
- Assigning the correct classification at creation
- Reviewing and updating classification when the data's sensitivity changes
- Defining and approving access to the data
- Ensuring the data is handled per this policy

---

## 6. Classification in Practice

### Labeling

| Format | How to Label |
|:---|:---|
| Documents (Word, PDF, PPT) | Header/footer label on every page |
| Emails | Subject line prefix: [CONFIDENTIAL] or [RESTRICTED] |
| Spreadsheets | Header row or first cell label |
| Code / repositories | README classification statement |
| Storage systems | Folder/bucket-level label + metadata tag |
| Databases | Schema-level or column-level sensitivity labels |

### Reclassification

Data may need to be reclassified when:
- Its sensitivity increases (e.g., an internal document becomes part of litigation)
- Its sensitivity decreases (e.g., a project transitions from pre-launch to public)
- Regulatory status changes

Reclassification requires Data Owner approval. Downclassification of Restricted data requires CISO approval.

---

## 7. Third-Party Handling

When sharing Confidential or Restricted data with third parties:
- A Data Processing Agreement (DPA) or equivalent must be in place
- The third party's classification and handling obligations must be documented
- Data must not be shared with third parties not covered by an appropriate agreement

---

## 8. Violations

Misclassification that leads to unauthorized exposure of Confidential or Restricted data is a security incident that must be reported per the Incident Response Policy (IR-POL-001).

---

## 9. Policy Review

Annual review, or following significant regulatory changes, new data types, or a data classification-related incident.

---

*Policy Owner: CISO / DPO | Approved by: [Executive Sponsor] | Classification: Internal*
