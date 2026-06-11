# Security Exception Policy

| Field | Value |
|:---|:---|
| Policy ID | GOV-EXC-001 |
| Version | 1.2 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 Cl.5.5 · NIST CSF 2.0 GV.PO · CIS Controls v8 — |

---

## 1. Purpose

Security policies exist to protect [ORGANIZATION] and its stakeholders. However, legitimate business needs occasionally require temporary or permanent deviations from established policy requirements. This policy defines the process for requesting, evaluating, approving, and monitoring security exceptions in a controlled, auditable manner.

A security exception is a formal, documented authorization to deviate from a specific security policy requirement. Exceptions are **not** approvals to ignore security — they are risk-informed decisions with documented compensating controls and defined expiration.

---

## 2. Scope

This policy applies to:
- All security policy exceptions across all policy domains
- All employees, contractors, and vendors requesting policy deviations
- All business units, systems, and processes covered by [ORGANIZATION]'s security policies

---

## 3. Exception Principles

- **Exceptions are temporary by default.** All exceptions expire and must be renewed.
- **Exceptions require compensating controls.** No exception is approved without documented risk mitigation.
- **Exceptions are risk-accepted, not risk-ignored.** The residual risk must be formally acknowledged.
- **No retroactive exceptions.** Violations discovered after the fact cannot be converted into exceptions.
- **No blanket exceptions.** Exceptions must be specific to a defined policy requirement, system, and time period.

---

## 4. Exception Categories

| Category | Description | Maximum Duration |
|:---|:---|:---:|
| **Temporary Operational** | Short-term deviation during system migration, project, or emergency | 90 days |
| **Technology Gap** | No technically viable compliant solution currently exists | 12 months |
| **Business Necessity** | Compliance would unacceptably impair critical business operations | 12 months |
| **Legacy System** | End-of-life system cannot meet current policy requirements | 6 months (with decom plan) |
| **Third-Party Constraint** | Vendor or regulatory requirement conflicts with internal policy | 12 months |

---

## 5. Exception Request Process

### Step 1: Submit Exception Request

The requesting business unit submits a completed Exception Request Form (see Appendix A) to the Security team via [security@organization.com / GRC platform]. The request must include:

- Policy ID and specific requirement being excepted
- System, process, or asset affected
- Business justification for the exception
- Proposed compensating controls
- Requested duration
- Requestor name, role, and business unit

### Step 2: Security Risk Assessment

The Security team assesses:
- Risk level of the exception (Likelihood × Impact)
- Adequacy of proposed compensating controls
- Whether the exception aligns with the risk appetite
- Regulatory or compliance implications

### Step 3: Review and Decision

| Risk Score | Required Approver | SLA |
|:---:|:---|:---:|
| 1–9 (Low/Minimal) | Security Manager | 5 business days |
| 10–14 (Medium) | CISO | 5 business days |
| 15–19 (High) | CISO + Risk Committee | 10 business days |
| 20–25 (Critical) | CISO + CEO + Legal | 10 business days |

**Possible outcomes:**
- **Approved** — Exception granted with conditions and expiry date
- **Conditionally Approved** — Approved subject to additional compensating controls
- **Deferred** — More information required before decision
- **Denied** — Risk is too high or business justification insufficient

### Step 4: Implementation of Compensating Controls

Before the exception becomes effective, all required compensating controls must be implemented and verified by the Security team.

### Step 5: Register and Monitor

Approved exceptions are logged in the Security Exception Register with:
- Exception ID, policy reference, system, owner, expiry date
- Compensating controls in place
- Approval chain and dates
- Next review date

### Step 6: Renewal or Closure

The exception owner is notified 30 days before expiry. The exception must be renewed (with updated justification), resolved (policy requirement now met), or escalated if still unresolvable.

---

## 6. Compensating Controls

Compensating controls must reduce the risk of the exception to an acceptable level. Examples:

| Exception Type | Example Compensating Controls |
|:---|:---|
| No MFA on legacy system | Network isolation; enhanced audit logging; admin-only access |
| Unencrypted data transfer | Transfer within internal trusted network only; strict access controls |
| EOL operating system | Hypervisor isolation; application whitelisting; no internet connectivity |
| Extended patch window | Vulnerability scanning; WAF/IPS coverage; incident monitoring |

---

## 7. Prohibited Exceptions

The following exceptions will **never** be approved:

- Exceptions that would result in direct violation of applicable law (GDPR, HIPAA, PCI DSS mandatory controls)
- Exceptions to the requirement to report security incidents
- Exceptions to the requirement for background checks on personnel with access to Restricted data
- Exceptions enabling permanent, unrestricted administrative access without MFA

---

## 8. Exception Register

All exceptions are tracked in the central Security Exception Register, reviewed by the CISO monthly. The register is available to Internal Audit upon request.

| Field | Description |
|:---|:---|
| Exception ID | Unique identifier (EXC-YYYY-NNN) |
| Policy Reference | Policy ID and section |
| Description | What policy requirement is excepted |
| System / Asset | Specific system, process, or data affected |
| Business Owner | Accountable business unit owner |
| Approved By | Approver name and role |
| Approval Date | Date of formal approval |
| Expiry Date | Date exception must be renewed or closed |
| Compensating Controls | Controls in place during exception period |
| Status | Active / Expired / Closed |

---

## 9. Violations

Unauthorized deviations from security policy that have not gone through this exception process will be treated as policy violations subject to enforcement under the Acceptable Use Policy (GOV-AUP-001).

---

## 10. Policy Review

This policy shall be reviewed annually and following any significant change to the security policy framework or risk appetite.

---

## Appendix A: Exception Request Form

| Field | Entry |
|:---|:---|
| **Exception Request ID** | EXC-[YYYY]-[NNN] |
| **Date Submitted** | |
| **Requestor Name** | |
| **Requestor Title** | |
| **Business Unit** | |
| **Policy ID and Section** | |
| **Specific Requirement Being Excepted** | |
| **Affected System / Asset / Process** | |
| **Business Justification** | |
| **Risk if Exception Not Granted** | |
| **Proposed Compensating Controls** | |
| **Requested Duration** | |
| **Requested Expiry Date** | |
| **Supporting Documentation** | |

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
