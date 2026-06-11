# Incident Response Policy

| Field | Value |
|:---|:---|
| Policy ID | IR-POL-001 |
| Version | 3.0 |
| Classification | Confidential |
| Owner | CISO / Head of Security Operations |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.24–5.28 · NIST CSF 2.0 RS.MA · CIS Controls v8 Ctrl.17 |

---

## 1. Purpose

This policy defines [ORGANIZATION]'s approach to preparing for, detecting, containing, eradicating, and recovering from security incidents. A structured incident response capability minimizes damage, reduces recovery time, and ensures compliance with breach notification obligations.

---

## 2. Scope

Applies to all security incidents affecting [ORGANIZATION]'s systems, data, personnel, or operations, and to all personnel with incident response responsibilities.

---

## 3. Incident Definition

A **security incident** is any event that:
- Actually or potentially threatens the confidentiality, integrity, or availability of information assets
- Violates [ORGANIZATION]'s security policies
- Involves unauthorized access to or use of [ORGANIZATION] systems or data

**Not an incident:** Expected system failures addressed by normal IT operations, planned maintenance, or service degradation without a security component.

---

## 4. Incident Severity Classifications

| Severity | Criteria | Response SLA | Escalation |
|:---:|:---|:---:|:---|
| **P1 — Critical** | Active breach, confirmed data exfiltration, ransomware, complete service loss, safety risk | 15 minutes | CISO + CEO + Legal within 30 min |
| **P2 — High** | Suspected breach, significant system compromise, major data exposure, major service degradation | 1 hour | CISO within 2 hours |
| **P3 — Medium** | Malware detected (contained), phishing (no credential compromise), policy violation with potential impact | 4 hours | Security Manager |
| **P4 — Low** | Failed login attempts (automated), policy violation (minor), false positive investigation | 24 hours | Analyst team |

Severity may be escalated at any time if new information indicates higher impact.

---

## 5. Incident Response Team

| Role | Responsibility |
|:---|:---|
| **Incident Commander** | CISO (P1/P2) or Security Manager (P3/P4) — overall incident authority |
| **Technical Lead** | SOC / Security Engineering — technical investigation and containment |
| **Communications Lead** | Legal / PR — internal and external communications |
| **Legal Counsel** | Advise on notification obligations and liability |
| **Business Owner** | Provide business context; authorize recovery actions |
| **IT Operations** | Execute containment, eradication, and recovery actions |
| **Executive Sponsor** | P1 only — CEO or COO for business-level decisions |

---

## 6. Incident Response Phases

### Phase 1: Preparation

- IR Plan maintained and tested at least annually (tabletop + simulation)
- IR team trained and contact list maintained (24/7 reachability)
- IR tools operational: SIEM, SOAR, forensics tools, IR ticketing
- Legal retainer and external IR firm engaged in advance
- Communication templates pre-approved by Legal

### Phase 2: Detection and Analysis

- Alerts from SIEM, EDR, DLP, threat intel, or user reports are triaged by the SOC
- SOC analyst validates the alert and opens an incident ticket
- Initial severity classification is assigned based on available information
- Incident Commander is notified per the escalation matrix above
- Evidence preservation begins immediately — logs, memory captures, disk images as appropriate

**Key questions at this phase:**
- What systems are affected?
- What data may have been accessed or exfiltrated?
- Is the attacker still active?
- Is the threat contained or spreading?

### Phase 3: Containment

**Short-term containment (immediate):**
- Isolate affected systems from the network (while preserving evidence)
- Revoke compromised credentials
- Block attacker-controlled IPs/domains at the firewall
- Preserve all evidence — do not reimage or power off without authorization from the Incident Commander

**Long-term containment:**
- Patch the exploited vulnerability (where identified)
- Deploy additional monitoring on affected systems and adjacent infrastructure
- Restrict access to affected systems to IR team only

### Phase 4: Eradication

- Identify and remove all attacker artifacts (malware, backdoors, persistence mechanisms)
- Identify and patch or mitigate the root cause vulnerability
- Purge all identified indicators of compromise (IOCs) from the environment
- Verify no residual attacker access exists

### Phase 5: Recovery

- Restore systems from clean, verified backups or rebuild from known-good state
- Re-validate security posture of recovered systems before returning to production
- Enhanced monitoring deployed on recovered systems for a minimum of 30 days
- Business stakeholders sign off on recovery completion

### Phase 6: Post-Incident Activity

- **After-Action Report (AAR)** completed within 5 business days for P1/P2; 15 days for P3
- AAR includes: timeline, root cause, impact, actions taken, gaps identified, recommendations
- Lessons learned reviewed by the Security team and Risk Committee
- Policy, process, or control improvements identified and tracked to completion
- Incident metrics reported to CISO monthly and to the Board quarterly

---

## 7. Evidence Handling

- Evidence must be collected with documented chain of custody
- Forensic images of affected systems must be taken before remediation where feasible
- Evidence must be stored in a secure, access-controlled location
- Evidence must not be altered, deleted, or overwritten without Legal counsel authorization
- Evidence retention: minimum 5 years, or as directed by Legal for ongoing litigation

---

## 8. Communication

### Internal Communication

- Incident details must be communicated only on a need-to-know basis
- Out-of-band communication (phone, in-person) is preferred for P1/P2 to avoid alerting an attacker still in the environment
- All incident communications must be documented

### External Communication

- Customer and partner notification is managed by Legal and Communications
- Regulatory notification timelines are managed by the DPO and Legal (see Breach Notification Policy IR-BN-001)
- No employee may make public statements about a security incident without Legal / PR approval
- Media inquiries are directed to [PR / Communications contact]

---

## 9. Reporting and Metrics

Monthly incident metrics reported to the CISO:

| Metric | Target |
|:---|:---:|
| Mean Time to Detect (MTTD) | ≤ 1 hour |
| Mean Time to Respond (MTTR) | ≤ 4 hours |
| P1/P2 incidents with completed AAR | 100% |
| Repeat incidents (same root cause) | 0 |

---

## 10. Testing

| Test Type | Frequency |
|:---|:---:|
| Tabletop exercise | Annual minimum |
| Full IR simulation (with recovery) | Every 2 years |
| Communication / notification drill | Annual |
| Contact list and tool verification | Quarterly |

---

## 11. Policy Review

Annual review, or following any P1 or P2 incident.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Confidential*
