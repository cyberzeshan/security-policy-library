# Change Management Policy

| Field | Value |
|:---|:---|
| Policy ID | OPS-CM-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / IT Operations |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.32 · NIST CSF 2.0 PR.IP-03 · CIS Controls v8 Ctrl.4 |

---

## 1. Purpose

This policy establishes requirements for managing changes to information systems, infrastructure, and applications in a controlled manner. Unauthorized or poorly planned changes are a leading cause of security incidents and outages. A structured change process reduces risk while enabling the business to evolve safely.

---

## 2. Scope

Applies to all changes to production systems, including:
- Infrastructure changes (servers, network devices, cloud resources)
- Application releases and configuration changes
- Database schema and data changes
- Security control changes (firewall rules, IAM policies, security tool configuration)
- Third-party and vendor-managed changes affecting [ORGANIZATION] systems

---

## 3. Change Types

| Type | Description | Approval Required | Lead Time |
|:---|:---|:---:|:---:|
| **Standard** | Pre-approved, low-risk, routine change (e.g., scheduled OS patch, documented procedure) | Pre-approved template | No additional lead time |
| **Normal** | Planned change with defined scope, testing, and rollback plan | CAB approval | 5 business days |
| **Emergency** | Urgent change to prevent or remediate an active incident or critical vulnerability | CISO + system owner verbal + post-hoc CAB | < 24 hours |

---

## 4. Change Advisory Board (CAB)

The Change Advisory Board reviews and approves Normal changes:

**Members:**
- IT Operations Manager (Chair)
- CISO or designated Security representative
- System/application owners affected by the change
- Network team representative (for network changes)

**Cadence:** Weekly CAB meeting. Emergency changes are reviewed asynchronously with post-hoc ratification at the next CAB.

---

## 5. Change Request Requirements

All Normal and Emergency changes must be documented in the change management system (ITSM / ticketing tool) with:

| Field | Requirement |
|:---|:---|
| Change ID | Auto-generated |
| Change Title | Brief description |
| Change Type | Standard / Normal / Emergency |
| System / Asset | Specific system(s) affected |
| Change Owner | Named individual accountable |
| Business Justification | Why the change is needed |
| Detailed Description | What will be changed, step-by-step |
| Risk Assessment | Potential security and operational risk |
| Security Impact | Does the change affect security controls? (Yes/No — if Yes, requires security review) |
| Test Plan | How the change will be tested pre-deployment |
| Rollback Plan | How to revert if the change fails |
| Maintenance Window | Date, time, and estimated duration |
| Approval Signatures | CAB members / CISO as required |
| Post-Change Verification | Steps to confirm success |

---

## 6. Security Review Requirements

A formal security review is required before CAB approval for changes that:
- Add, remove, or modify firewall rules, network ACLs, or security groups
- Modify IAM policies, roles, or permissions
- Introduce new third-party software or services
- Affect authentication or authorization mechanisms
- Modify or disable security controls (logging, EDR, DLP)
- Introduce new data flows involving Confidential or Restricted data
- Affect public-facing systems

Security review is conducted by the Security team and documented in the change request.

---

## 7. Change Freeze Periods

Change freezes restrict Normal changes to prevent disruption during high-risk periods:

| Period | Restriction | Override Authority |
|:---|:---|:---:|
| End-of-quarter financial close (final 5 business days) | No Normal changes to financial systems | CFO + CISO |
| Major product releases (±48 hours) | No infrastructure or security changes | CTO + CISO |
| Holiday periods (defined annually) | No Normal changes | CISO + COO |
| Active security incident | No changes except remediation | Incident Commander |

Emergency changes are still permitted during freeze periods with appropriate approvals.

---

## 8. Unauthorized Changes

Changes made to production systems outside the change management process are unauthorized changes and are treated as security incidents:

- Unauthorized changes must be reported to the SOC immediately upon discovery
- The SOC investigates the cause and impact
- The system may be rolled back pending investigation
- Individuals making unauthorized changes are subject to disciplinary action

Automated tools (SIEM, FIM, CSPM) detect unauthorized configuration changes and alert the SOC.

---

## 9. Post-Change Review

For all Normal and Emergency changes:
- Post-implementation review is completed within 5 business days
- Verification confirms the change achieved its objective without unintended side effects
- Emergency changes are reviewed by the CAB at the next scheduled meeting
- Failed changes are documented with root cause analysis

---

## 10. Policy Review

Annual review, or following a change-related security incident or major ITSM tool change.

---

*Policy Owner: CISO / IT Operations | Approved by: [Executive Sponsor] | Classification: Internal*
