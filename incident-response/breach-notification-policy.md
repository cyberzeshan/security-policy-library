# Security Breach Notification Policy

| Field | Value |
|:---|:---|
| Policy ID | IR-BN-001 |
| Version | 2.0 |
| Classification | Confidential |
| Owner | Data Protection Officer (DPO) / CISO |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.26 · NIST CSF 2.0 RS.CO · GDPR Art.33–34 · CCPA |

---

## 1. Purpose

This policy defines [ORGANIZATION]'s obligations and process for notifying regulators, customers, and other affected parties following a security breach or data breach. Timely, accurate notification is a legal requirement under multiple regulations and is critical to maintaining stakeholder trust.

---

## 2. Scope

Applies to all confirmed or reasonably suspected security breaches involving personal data, regulated data, or confidential organizational data, and to all personnel involved in breach assessment and notification.

---

## 3. Definitions

| Term | Definition |
|:---|:---|
| **Security breach** | Any incident resulting in unauthorized access, disclosure, alteration, loss, or destruction of [ORGANIZATION] data |
| **Personal data breach** | A security breach involving personal data (as defined under GDPR / applicable privacy law) |
| **Notifiable breach** | A breach meeting the threshold for mandatory regulatory or individual notification |
| **Data controller** | [ORGANIZATION] in its role as the entity determining the purpose and means of processing personal data |
| **Data processor** | A third party processing data on behalf of [ORGANIZATION] |

---

## 4. Regulatory Notification Requirements

[ORGANIZATION] operates under the following notification obligations:

### 4.1 GDPR (EU/UK)

| Obligation | Deadline | Recipient | Threshold |
|:---|:---:|:---|:---|
| Supervisory Authority notification | 72 hours from awareness | Lead DPA (e.g., ICO, CNIL) | Breach likely to result in a risk to individuals' rights and freedoms |
| Individual notification | Without undue delay | Affected data subjects | Breach likely to result in **high risk** to individuals |

**72-hour clock starts:** When the organization has a reasonable degree of certainty that a personal data breach has occurred — not when investigation is complete.

**GDPR Article 33 notification must include (where known):**
- Nature of the breach and categories/approximate number of data subjects and records affected
- Name and contact of the DPO
- Likely consequences of the breach
- Measures taken or proposed to address the breach

### 4.2 US State Privacy Laws

| Law | Jurisdiction | Notification Deadline | Recipient |
|:---|:---|:---:|:---|
| CCPA / CPRA | California | "Expedient" / no set deadline | Affected California residents; California AG if > 500 residents |
| SHIELD Act | New York | "Expedient" | Affected NY residents; AG if ≥ 500 residents |
| [Insert applicable states] | [State] | [Deadline] | [Recipients] |

### 4.3 Sector-Specific Requirements

| Regulation | Deadline | Recipient |
|:---|:---:|:---|
| HIPAA (if applicable) | 60 days from discovery | HHS + affected individuals (500+ = media) |
| PCI DSS (if applicable) | Immediately | Card brands + acquiring bank |
| SOX (if applicable) | As required | SEC / auditors |

---

## 5. Breach Notification Process

### Step 1: Breach Discovery and Escalation (0–4 hours)

- Incident discovered via SOC alert, employee report, vendor notification, or external discovery
- SOC opens an incident ticket and escalates to the Incident Commander per the IR Policy (IR-POL-001)
- DPO is notified immediately for any incident involving personal data
- Legal counsel is notified for any incident with potential notification obligations

### Step 2: Initial Assessment (0–24 hours)

The DPO and CISO conduct an initial assessment to determine:
- Does the incident constitute a personal data breach?
- What categories and approximate volume of personal data are affected?
- What is the likely risk to individuals?
- Is regulatory notification required?

**If GDPR notification threshold is met, the 72-hour clock is running from this point.**

### Step 3: Regulatory Notification (Within 72 hours of awareness — GDPR)

- DPO prepares the regulatory notification using the template in Appendix A
- Legal counsel reviews and approves the notification
- Notification submitted to the relevant supervisory authority
- If full details are not available within 72 hours, a partial initial notification is submitted with a commitment to provide further information — the 72-hour deadline cannot be extended

### Step 4: Individual Notification (If Required)

If the breach is likely to result in high risk to individuals:
- Legal and Communications prepare individual notification content
- Notifications are sent via email and/or postal mail to affected individuals
- Notification includes: nature of the breach, data affected, likely consequences, measures taken, contact for questions
- [ORGANIZATION] does not charge individuals for notifications or remediation services (e.g., credit monitoring offered free)

### Step 5: Third-Party Notifications

- Payment card brands and acquiring bank are notified immediately for any breach involving card data
- Affected business partners or vendors are notified per contractual obligations
- If a third-party processor caused the breach, the processor must notify [ORGANIZATION] immediately to enable [ORGANIZATION] to meet its notification deadlines

### Step 6: Documentation

All breach notification activities are documented including:
- Date and nature of breach
- Assessment conclusions and risk determinations
- Notification timeline (who was notified, when, and by what method)
- Content of notifications sent
- Regulatory responses received

Documentation is retained for a minimum of 5 years.

---

## 6. Breach Communication Principles

- All external communications about a breach are reviewed and approved by Legal and Communications before sending
- No employee makes public statements about a breach without authorization
- Notifications are factual, clear, and non-speculative
- [ORGANIZATION] does not minimize, deflect, or delay notification to protect its reputation
- Crisis PR support is engaged for P1 breaches involving large volumes of personal data

---

## 7. Non-Notifiable Breaches

Not all security incidents meet the notification threshold. A breach that is unlikely to result in risk to individuals (e.g., encrypted data lost with key destroyed, accidental internal disclosure with no external access) may not require regulatory or individual notification. This determination must be documented by the DPO with Legal sign-off.

Non-notifiable breaches are still recorded internally and reviewed as part of the incident management process.

---

## 8. Testing

The breach notification process is tested as part of the annual IR tabletop exercise, including:
- Notification decision tree walkthrough
- Template review and pre-approval
- Contact list verification for regulators and Legal

---

## 9. Policy Review

Annual review, or following a notifiable breach or changes to applicable privacy regulations.

---

## Appendix A: GDPR Supervisory Authority Notification Template

**To:** [Supervisory Authority name and contact]
**From:** [DPO name, title, email, phone]
**Re:** Personal Data Breach Notification — Article 33 GDPR
**Date:** [Date]

| Field | Detail |
|:---|:---|
| Nature of the breach | [Description of the incident] |
| Categories of personal data | [e.g., names, email addresses, health data] |
| Approximate number of data subjects | [Number or range] |
| Approximate number of records | [Number or range] |
| Likely consequences | [Risk to individuals] |
| Measures taken / proposed | [Containment, remediation, individual notification] |
| DPO contact | [Name, email, phone] |
| Further information | [Yes/No — if yes, expected date of follow-up] |

---

*Policy Owner: DPO / CISO | Approved by: [Executive Sponsor] | Classification: Confidential*
