# Identity Lifecycle Management Policy

| Field | Value |
|:---|:---|
| Policy ID | AC-ILM-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.16–5.18 · NIST CSF 2.0 PR.AA · CIS Controls v8 Ctrl.6 |

---

## 1. Purpose

This policy governs the complete lifecycle of digital identities within [ORGANIZATION] — from creation at onboarding through modification during role changes to deprovisioning at termination. Proper identity lifecycle management prevents unauthorized access, reduces insider risk, and ensures compliance with audit requirements.

---

## 2. Scope

Applies to all digital identities managed by [ORGANIZATION], including:
- Employee accounts (all employment types)
- Contractor and vendor accounts
- Service accounts and system accounts
- Shared accounts (where permitted)

---

## 3. Identity Lifecycle Stages

### Stage 1: Joiner (Onboarding)

**Trigger:** HR issues formal offer acceptance / start date confirmation

**Process:**
1. HR submits a New User Access Request to IT at least **3 business days** before the start date
2. The request specifies the role, department, start date, and required access profile
3. IT provisions accounts based on the approved role-based access profile
4. Accounts are created but **not activated** until the first day of employment
5. Initial credentials are delivered via secure channel separate from the username
6. The user is required to change their initial password at first login
7. MFA enrollment must be completed within the first working day

**Access provisioned must be limited to what is required for the role — no additional access without a separate approved request.**

---

### Stage 2: Mover (Role Changes)

**Trigger:** HR or manager submits a role change notification

**Process:**
1. Manager submits a Role Change Request to IT within **2 business days** of the effective date
2. IT reviews current access against the new role's access profile
3. Access no longer appropriate to the new role is removed within **5 business days**
4. New access required for the role is provisioned following the standard request process
5. No access from the prior role is retained without a separate business justification and approval

**Principle:** Role changes trigger a full access re-evaluation, not just an additive provisioning.

---

### Stage 3: Leaver (Offboarding)

**Trigger:** HR notifies IT and Security of an employee separation

**SLAs:**

| Separation Type | Account Disable SLA |
|:---|:---:|
| Involuntary termination | Immediately — same day, ideally within 1 hour of notification |
| Voluntary resignation | On or before the last day of employment |
| Contractor engagement end | On or before the last day of engagement |
| Vendor access expiry | On the expiry date defined in the access request |

**Process:**
1. HR notifies IT Security via the secure offboarding ticket on the day the decision is made (involuntary) or the last working day (voluntary)
2. IT disables (not deletes) all accounts associated with the individual
3. Active sessions are terminated immediately
4. Credentials are revoked (tokens, API keys, certificates)
5. Physical access (badge) is deactivated
6. A 30-day post-departure access review confirms no residual active access
7. Accounts are retained (disabled) for [90 days] then deleted, subject to legal/HR hold requirements
8. Organizational data on personal devices is remotely wiped where MDM enrollment exists

---

## 4. Periodic Access Reviews (Recertification)

All access must be periodically recertified to ensure continued appropriateness:

| Access Type | Review Frequency | Reviewer |
|:---|:---:|:---|
| Standard user access | Quarterly | System/data owner |
| Privileged access | Monthly | CISO / IAM team |
| Dormant accounts (>30 days inactive) | Monthly | IAM team |
| Contractor / vendor access | Quarterly | Engagement manager |
| Service accounts | Quarterly | System owner |

**Recertification process:**
- Reviewers receive a list of current access assignments for their systems
- They must confirm (re-certify) each assignment as still appropriate or flag for removal
- Access flagged as no longer needed must be removed within 5 business days
- Failure to complete recertification within the review window triggers escalation to the CISO

---

## 5. Orphaned Account Management

An orphaned account is an active account with no identifiable, active owner.

- IT and IAM perform monthly scans for accounts not associated with an active HR record
- Orphaned accounts are disabled within **48 hours** of discovery
- Any account inactive for more than **30 days** is flagged for review
- Accounts inactive for more than **60 days** are disabled pending investigation

---

## 6. Shared and Group Accounts

Shared accounts are strongly discouraged. Where technically required:
- Shared accounts must be documented, justified, and approved by the CISO
- The shared account must have an identified owner responsible for its management
- All users of the shared account must be documented
- Shared account usage must be logged and attributable
- Shared accounts are reviewed monthly

---

## 7. Audit and Compliance

Identity lifecycle processes produce audit trails that are:
- Retained for a minimum of [3 years]
- Available to Internal Audit and regulators upon request
- Reviewed quarterly by the CISO

---

## 8. Policy Review

Annual review, or following significant changes to HR processes, IT systems, or regulatory requirements.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
