# Vendor Security Assessment Policy

| Field | Value |
|:---|:---|
| Policy ID | VND-VSA-001 |
| Version | 1.2 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / VP Risk |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.21 · NIST CSF 2.0 GV.SC-06 · CIS Controls v8 Ctrl.15 |

---

## 1. Purpose

This policy defines the methodology and requirements for assessing the security posture of third-party vendors before engagement and on a recurring basis. Assessments ensure that vendors entrusted with [ORGANIZATION]'s data and systems meet an acceptable security baseline.

---

## 2. Scope

Applies to all security assessments of Tier 1, 2, and 3 vendors as defined in the Third-Party Risk Management Policy (VND-TPR-001).

---

## 3. Assessment Methods by Tier

| Method | Tier 1 | Tier 2 | Tier 3 |
|:---|:---:|:---:|:---:|
| Full security questionnaire (85+ controls) | ✅ | — | — |
| Standard questionnaire (40 controls) | — | ✅ | — |
| Abbreviated questionnaire (15 controls) | — | — | ✅ |
| Audit report review (SOC 2, ISO 27001, etc.) | ✅ | ✅ | Optional |
| Evidence request (policies, scan results) | ✅ | As needed | — |
| On-site assessment | High-risk Tier 1 | — | — |
| Continuous monitoring (breach intelligence) | ✅ | ✅ | — |
| Penetration test result review | ✅ | Optional | — |

The standard security questionnaire is provided in the Third-Party Risk Questionnaire template in the risk-management-playbook repository.

---

## 4. Assessment Domains

All Tier 1 assessments cover the following control domains:

| Domain | Controls Assessed |
|:---|:---|
| Security Governance | Policies, CISO, risk management, insurance |
| Identity and Access Management | MFA, least privilege, access reviews, PAM |
| Data Protection | Encryption, classification, retention, disposal |
| Network Security | Segmentation, firewall, IDS/IPS, vulnerability scanning |
| Endpoint Security | EDR, MDM, patching |
| Application Security | SDLC, SAST, DAST, pentest |
| Incident Response | IRP, detection capability, notification SLA |
| Business Continuity | BCP, DRP, backup testing |
| Cloud Security | CSPM, IAM, storage security, logging |
| Sub-Processor Management | Disclosure, controls, accountability |
| Compliance | Frameworks, audit reports, findings status |
| Physical Security | Access controls, surveillance, media disposal |

---

## 5. Assessment Process

### Step 1: Initiation

- Business owner submits vendor onboarding request with proposed engagement scope
- Security team assigns vendor tier and selects appropriate assessment method
- Vendor is contacted and questionnaire is issued
- Assessment completion deadline: 10 business days for Tier 1; 5 days for Tier 2/3

### Step 2: Questionnaire Completion

- Vendor completes the questionnaire via [TPRM platform / email / secure portal]
- Vendor provides supporting evidence for key controls:
  - Current SOC 2 Type II or ISO 27001 certificate (if available)
  - Most recent penetration test executive summary
  - Security policy attestation
  - Any outstanding audit findings and remediation status

### Step 3: Review and Scoring

Security team reviews questionnaire responses and scores each domain:

| Score | Meaning |
|:---:|:---|
| 4 | Control fully implemented and evidenced |
| 3 | Control implemented; minor gaps |
| 2 | Control partially implemented; notable gaps |
| 1 | Control minimally implemented; significant gaps |
| 0 | Control not implemented |

**Overall vendor risk rating:**

| Score % | Rating | Engagement Recommendation |
|:---:|:---:|:---|
| 85–100% | ✅ Low Risk | Approve |
| 70–84% | 🟡 Medium Risk | Conditional approval; remediation plan required |
| 50–69% | 🟠 High Risk | Approval with compensating controls; CISO sign-off required |
| < 50% | 🔴 Critical Risk | Do not engage; escalate to Risk Committee |

### Step 4: Findings and Remediation

- Assessment findings are shared with the vendor categorized as Critical, High, Medium, or Low
- **Critical findings:** Vendor must remediate within 30 days or provide an acceptable compensating control; engagement cannot proceed
- **High findings:** Vendor provides a remediation plan within 30 days; engagement may proceed with contractual remediation commitment
- **Medium/Low findings:** Tracked and reviewed at next annual reassessment

### Step 5: Decision and Documentation

- Assessment outcome is documented in the TPRM system with scoring, findings, and decision rationale
- Approval decisions are logged with the approver identity and date
- Assessment report is retained for a minimum of 5 years

---

## 6. Ongoing Monitoring

In addition to formal reassessments:

| Activity | Frequency |
|:---|:---:|
| Vendor breach intelligence monitoring | Continuous (automated) |
| Certificate validity check (SOC 2 / ISO 27001) | Quarterly |
| Annual reassessment questionnaire | Annual |
| Open findings status review | Quarterly |

If a vendor suffers a security breach, the Security team initiates an immediate out-of-cycle assessment regardless of the last assessment date.

---

## 7. Assessment Documentation

The TPRM system maintains:
- Vendor profile (tier, engagement scope, contract dates)
- All questionnaire submissions and evidence
- Assessment scores and risk ratings
- Findings and remediation status
- Approval decisions and approver chain
- Assessment history

---

## 8. Policy Review

Annual review, or following a vendor-related security incident or changes to the assessment framework.

---

*Policy Owner: CISO / VP Risk | Approved by: [Executive Sponsor] | Classification: Internal*
