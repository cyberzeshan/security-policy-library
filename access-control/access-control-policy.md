# Access Control Policy

| Field | Value |
|:---|:---|
| Policy ID | AC-POL-001 |
| Version | 3.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.15 · NIST CSF 2.0 PR.AA · CIS Controls v8 Ctrl.5,6 |

---

## 1. Purpose

This policy establishes requirements for controlling access to [ORGANIZATION]'s information systems, applications, networks, and data. It ensures that access is granted only to authorized individuals for legitimate business purposes, at the appropriate level of privilege, and is removed promptly when no longer required.

---

## 2. Scope

Applies to all systems, applications, databases, and network resources owned or managed by [ORGANIZATION], and to all personnel (employees, contractors, vendors) who access them.

---

## 3. Core Access Control Principles

### 3.1 Least Privilege
Access rights shall be the minimum necessary to perform assigned duties. Broad or administrative access shall not be assigned where narrower access is sufficient.

### 3.2 Need to Know
Access to sensitive data and systems is granted only when there is a documented, legitimate business need.

### 3.3 Separation of Duties
Conflicting duties (e.g., requesting and approving the same transaction) shall be separated across different roles to prevent fraud and error.

### 3.4 Default Deny
All access is denied by default. Access must be explicitly granted through the provisioning process.

---

## 4. Access Provisioning

### 4.1 Access Request Process

All access requests must:
- Be submitted by the user's direct manager or an authorized system owner
- Include a specific business justification
- Identify the system, application, or data being requested
- Specify the required access level (read / read-write / admin)
- Be approved by the system/data owner before provisioning

IT shall not provision access without a completed, approved request.

### 4.2 New Employee Access

- Access is provisioned after HR formally notifies IT of the hire
- Access is scoped to role requirements defined in the job description
- Access must not be granted before the employee's first working day

### 4.3 Role-Based Access Control (RBAC)

Where technically feasible, access shall be managed through roles rather than individual assignments. Roles shall be:
- Defined by the system owner in collaboration with HR and Security
- Reviewed quarterly for continued appropriateness
- Documented in the access control matrix

---

## 5. Access Reviews

| Review Type | Frequency | Owner |
|:---|:---:|:---|
| All user access reviews | Quarterly | System/data owners |
| Privileged access reviews | Monthly | CISO / IAM team |
| Dormant account review (inactive >30 days) | Monthly | IT/IAM |
| Third-party access review | Quarterly | Vendor manager |
| Access after role change | Within 5 business days | Manager + IT |

Access that cannot be re-justified during a review must be revoked within 5 business days.

---

## 6. Access Revocation

| Trigger | Revocation SLA |
|:---|:---:|
| Employee termination (voluntary or involuntary) | Same day — within 4 hours of HR notification |
| Contractor engagement end | End of contract date — within 4 hours |
| Role change (transfer, promotion, demotion) | Within 5 business days — access adjusted to new role |
| Security incident involving the account | Immediate — within 1 hour |
| Access no longer required (identified in review) | Within 5 business days |

HR must notify IT and Security on the same day any employee separation is finalized.

---

## 7. Authentication Requirements

| System Type | Minimum Authentication Requirement |
|:---|:---|
| All systems | Unique username + strong password |
| Remote access (VPN, Zero Trust) | MFA required |
| Email and productivity suite | MFA required |
| Financial systems | MFA required |
| Admin / privileged accounts | Phishing-resistant MFA (FIDO2/passkey) |
| Customer-facing systems | MFA strongly recommended; risk-assessed per system |

Shared accounts are prohibited except where technically unavoidable (e.g., shared service accounts), and must be documented, justified, and tightly controlled.

---

## 8. Third-Party and Vendor Access

- All vendor access must be provisioned through the standard access request process
- Vendor access must have a defined expiry date tied to the engagement period
- Vendors shall be granted only the minimum access required for their specific task
- Vendor access must use individual accounts — shared vendor accounts are prohibited
- All vendor access is logged and auditable
- Remote vendor access requires MFA and must traverse the organization's approved access channel (VPN/PAM)

---

## 9. Service Accounts and System Accounts

- Service accounts must be created with a documented business purpose and an identified owner
- Service accounts must not be used for interactive human logins
- Service account credentials must be managed in the approved secrets management or PAM solution
- Service accounts must follow least privilege — scoped to the specific service's requirements

---

## 10. Logging and Monitoring

All access to sensitive systems and data shall be logged. Logs must include:
- User identity
- Timestamp
- Resource accessed
- Action performed (read, write, delete, admin)
- Source IP / device

Access logs are reviewed by the SOC as part of the Logging and Monitoring Policy (OPS-LM-001).

---

## 11. Exceptions

Exceptions to this policy require submission via the Security Exception Policy (GOV-EXC-001) and CISO approval.

---

## 12. Policy Review

Annual review, or following any significant change to the access management environment or regulatory requirements.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
