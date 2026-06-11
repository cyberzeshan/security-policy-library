# Business Continuity Policy

| Field | Value |
|:---|:---|
| Policy ID | IR-BCP-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | CISO / Chief Operating Officer (COO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.29–5.30 · NIST CSF 2.0 RC.RP · CIS Controls v8 Ctrl.11 |

---

## 1. Purpose

This policy establishes [ORGANIZATION]'s commitment to maintaining critical business operations during and after disruptive events — including cyberattacks, natural disasters, infrastructure failures, and pandemics. Business continuity ensures that [ORGANIZATION] can protect its customers, employees, and obligations regardless of circumstances.

---

## 2. Scope

Applies to all critical business processes, supporting systems, and personnel of [ORGANIZATION]. The Business Continuity Program consists of:
- **Business Impact Analysis (BIA)** — identifying critical processes and their RTOs/RPOs
- **Business Continuity Plans (BCPs)** — maintaining operations during disruption
- **Disaster Recovery Plans (DRPs)** — restoring IT systems after disruption
- **Crisis Management Plan** — executive-level decision-making and communications

---

## 3. Recovery Objectives

### Recovery Time Objective (RTO)
The maximum acceptable time from disruption to restoration of a process or system.

### Recovery Point Objective (RPO)
The maximum acceptable data loss, expressed as a time period (e.g., 4-hour RPO means restore from a backup no older than 4 hours).

### Business Impact Analysis

A formal BIA (see Business Impact Analysis template in the risk-management-playbook) must be maintained and reviewed annually. The BIA defines RTOs and RPOs for all critical processes. These targets inform infrastructure design, backup configuration, and continuity investments.

---

## 4. Continuity Requirements

### 4.1 Critical Process Identification

Each business unit must identify its critical processes — those that, if disrupted for more than their MTD (Maximum Tolerable Downtime), would cause unacceptable harm. Critical processes are documented in the BIA.

### 4.2 Single Points of Failure

Single points of failure (SPOF) in critical processes or systems must be:
- Identified in the BIA
- Assigned a risk rating
- Mitigated with redundancy, failover, or documented manual workarounds

### 4.3 Backup Requirements

| Asset Type | Backup Frequency | Retention | Offsite / Cloud Copy | Test Frequency |
|:---|:---:|:---:|:---:|:---:|
| Critical databases | Continuous or hourly | 30 days | Required | Monthly |
| Application servers | Daily | 14 days | Required | Quarterly |
| Endpoints (managed) | Daily | 7 days | Cloud backup | Quarterly |
| Configuration / IaC | Every commit (git) | Indefinite | Required | N/A |
| SaaS data (critical) | Per vendor SLA | Per retention policy | Verify vendor SLA | Annual |

**Backup protection:**
- All backups must be encrypted (AES-256)
- Backups must be stored in a geographically separate location from production (at minimum, a different availability zone; ideally a different region)
- Backup access must be restricted to authorized personnel
- Immutable backups (write-once) are required for Restricted data to prevent ransomware encryption

### 4.4 Backup Testing

Backups are only as good as their ability to restore. Restoration tests are mandatory:

| Test Type | Frequency | Owner |
|:---|:---:|:---|
| Critical database restore | Monthly | IT Ops |
| Full system restore (critical server) | Quarterly | IT Ops |
| Application recovery test | Semi-annual | IT Ops + App Owner |
| Full DRP simulation | Annual | CISO + COO |

All restoration tests are documented; failures are escalated to the CISO.

---

## 5. Disaster Recovery

### 5.1 DR Architecture Requirements

Critical systems must be designed for recovery within their defined RTO:

| Recovery Tier | RTO | Architecture |
|:---:|:---:|:---|
| Tier 1 (Critical) | ≤ 4 hours | Active-active or active-passive failover; automated failover preferred |
| Tier 2 (High) | ≤ 24 hours | Warm standby; manual failover with runbook |
| Tier 3 (Standard) | ≤ 72 hours | Cold standby; restore from backup |

### 5.2 DR Plan Requirements

Each critical system must have a documented DR Plan containing:
- Step-by-step recovery procedures
- Required personnel and contacts
- Dependencies (other systems that must be recovered first)
- Estimated recovery time
- Rollback procedures if recovery fails
- Verification steps to confirm successful recovery

---

## 6. Crisis Management

### 6.1 Crisis Triggers

A crisis is declared by the CEO or COO when a disruption:
- Affects multiple critical business processes simultaneously
- Has significant customer, regulatory, or reputational impact
- Requires executive-level decision authority
- Requires external communication (customers, media, regulators)

### 6.2 Crisis Management Team

| Role | Member |
|:---|:---|
| Crisis Commander | CEO / COO |
| Security Lead | CISO |
| Communications Lead | Head of PR / Marketing |
| Legal Lead | General Counsel |
| Operations Lead | VP Operations |
| IT Lead | CTO / Head of IT |

### 6.3 Crisis Communication

- Internal updates to employees are issued at regular intervals during a crisis (minimum every 2 hours for P1)
- External communication is coordinated by Legal and PR
- Customers are notified of service disruptions per SLA obligations and applicable law
- All external crisis communications are approved by the CEO and Legal before release

---

## 7. Testing and Exercises

| Activity | Frequency | Participants |
|:---|:---:|:---|
| Tabletop exercise (scenario-based) | Annual | Leadership + IR team |
| BCP walkthrough | Annual | Business unit owners |
| Full DRP test (actual failover) | Annual | IT Ops + Security |
| Communication tree test | Semi-annual | IR + Crisis team |
| Backup restoration spot-checks | Monthly | IT Ops |

Exercise results are documented and reviewed; gaps are tracked to closure in the risk register.

---

## 8. Plan Maintenance

| Trigger | Action |
|:---|:---|
| Annual review cycle | Full BCP/DRP review and update |
| Major organizational change | Update affected BCP sections |
| Major technology change | Update affected DRP sections |
| Post-incident lessons learned | Incorporate improvements |
| Exercise findings | Address identified gaps |

Plans are maintained in the [designated repository], version-controlled, and accessible to the BCP team 24/7 (including offline copies for scenarios where systems are unavailable).

---

## 9. Policy Review

Annual review, or following activation of the BCP, a DR event, or a significant change to critical business processes or technology.

---

*Policy Owner: CISO / COO | Approved by: CEO | Classification: Internal*
