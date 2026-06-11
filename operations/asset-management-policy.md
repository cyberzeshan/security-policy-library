# Asset Management Policy

| Field | Value |
|:---|:---|
| Policy ID | OPS-AM-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / IT Operations |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.9 · NIST CSF 2.0 ID.AM · CIS Controls v8 Ctrl.1,2 |

---

## 1. Purpose

You cannot protect what you don't know you have. This policy establishes requirements for maintaining a complete, accurate inventory of [ORGANIZATION]'s hardware and software assets, assigning ownership, and managing the asset lifecycle from acquisition to secure disposal.

---

## 2. Scope

Applies to all hardware and software assets owned, leased, or managed by [ORGANIZATION], including:
- Physical hardware (servers, workstations, laptops, mobile devices, network equipment, IoT)
- Virtual machines, containers, and cloud-based compute resources
- Software applications (commercial, open-source, internally developed)
- SaaS and cloud services
- Data assets (covered in the Data Classification Policy DP-CLS-001)

---

## 3. Asset Inventory Requirements

### 3.1 Hardware Inventory

All hardware assets must be recorded in the Configuration Management Database (CMDB) with:

| Field | Required |
|:---|:---:|
| Asset ID | ✅ |
| Asset type (server, laptop, switch, etc.) | ✅ |
| Make / model / serial number | ✅ |
| Operating system and version | ✅ |
| Business owner | ✅ |
| IT owner / administrator | ✅ |
| Physical location or cloud region | ✅ |
| Network address (IP/MAC) | ✅ |
| Classification (critical / standard / low) | ✅ |
| Date of acquisition | ✅ |
| Warranty / support end date | ✅ |
| Disposal date | ✅ when applicable |

### 3.2 Software Inventory

All software applications must be recorded with:

| Field | Required |
|:---|:---:|
| Application name and version | ✅ |
| Vendor / publisher | ✅ |
| License type and count | ✅ |
| Business owner | ✅ |
| Systems it runs on | ✅ |
| Data classification of data processed | ✅ |
| Support / EOL date | ✅ |

### 3.3 Cloud and SaaS Inventory

All cloud accounts and SaaS services must be inventoried, including:
- Cloud provider and account ID
- Purpose and business owner
- Data stored or processed (classification level)
- Authentication method (SSO-integrated or standalone)
- Monthly/annual cost

---

## 4. Asset Classification

Assets are classified by criticality to prioritize security investment:

| Criticality | Criteria | Examples |
|:---:|:---|:---|
| **Critical** | Directly supports revenue, holds Restricted data, or whose failure causes significant outage | Production databases, payment systems, ERP, authentication services |
| **High** | Supports core business operations; holds Confidential data | Internal application servers, HR systems, source code repositories |
| **Standard** | Business support systems with limited data sensitivity | Employee laptops, internal wikis, dev/test systems |
| **Low** | Peripheral devices; no sensitive data | Printers, meeting room displays, guest Wi-Fi APs |

---

## 5. Asset Ownership

Every asset must have:
- **Business Owner** — The business stakeholder accountable for the asset's use and data
- **Technical Owner** — The IT/engineering team responsible for the asset's maintenance and security

Unowned assets are a security risk and must be assigned within **5 business days** of discovery.

---

## 6. Asset Lifecycle Management

### 6.1 Procurement

- All new hardware and software must go through the IT procurement process before purchase
- Security review is required for any software or SaaS service that will process Confidential or Restricted data
- Shadow IT (unapproved systems processing organizational data) is prohibited

### 6.2 Onboarding

- New assets are registered in the CMDB within **24 hours** of deployment
- Security baseline configuration must be applied before the asset goes live (see hardening standards)
- New assets must be enrolled in patch management and vulnerability scanning systems

### 6.3 Maintenance

- CMDB records must be updated within **5 business days** of any change to an asset (OS upgrade, relocation, ownership change)
- Quarterly CMDB reconciliation against actual scanned inventory to identify discrepancies

### 6.4 Decommissioning and Disposal

- Assets pending decommission must be flagged in the CMDB
- All data must be securely wiped prior to disposal per the Data Handling Policy (DP-DHR-001)
- Hardware must be disposed of via an approved, certified IT asset disposal (ITAD) vendor
- A certificate of data destruction must be obtained and retained for Confidential/Restricted assets
- Disposal date and method must be recorded in the CMDB

---

## 7. Unauthorized Assets (Shadow IT)

- The SOC and network team scan for unauthorized devices on the network monthly
- Unauthorized devices are quarantined until their legitimacy is confirmed
- Unauthorized SaaS services processing organizational data must be brought into the approved inventory or decommissioned
- Personnel who deploy unauthorized assets without approval are subject to disciplinary action

---

## 8. Mobile Device Management (MDM)

All mobile devices (smartphones, tablets) used to access organizational email or data must be enrolled in the corporate MDM solution. MDM-enrolled devices must have:
- Screen lock with PIN/biometric (≤ 5-minute timeout)
- Full device encryption enabled
- Remote wipe capability active
- Ability for [ORGANIZATION] to selectively wipe organizational data

---

## 9. Reporting

Quarterly asset management report to CISO:

| Metric | Target |
|:---|:---:|
| CMDB coverage (known assets vs. scanned) | ≥ 98% |
| Unowned assets | 0 |
| EOL assets in production | Report and trend |
| Unauthorized devices detected | Report and trend |

---

## 10. Policy Review

Annual review, or following significant changes to the asset estate or CMDB tooling.

---

*Policy Owner: CISO / IT Operations | Approved by: [Executive Sponsor] | Classification: Internal*
