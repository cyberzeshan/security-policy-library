# Security Awareness and Training Policy

| Field | Value |
|:---|:---|
| Policy ID | GOV-SAT-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 Cl.6.3 · NIST CSF 2.0 PR.AT · CIS Controls v8 Ctrl.14 |

---

## 1. Purpose

This policy establishes requirements for security awareness and training to ensure that all personnel understand their security responsibilities, recognize threats, and maintain behaviors that protect [ORGANIZATION]'s information assets.

Security incidents frequently exploit human behavior. This policy reduces human risk through consistent, measurable training and awareness activities.

---

## 2. Scope

Applies to:
- All employees (full-time, part-time, temporary)
- All contractors and consultants with access to [ORGANIZATION] systems
- Board members and executive leadership (targeted content)
- Third-party vendors with privileged or persistent access

---

## 3. Training Requirements

### 3.1 General Security Awareness Training

| Audience | Frequency | Completion Deadline | Delivery |
|:---|:---:|:---:|:---|
| All employees | Annual | Within 30 days of assignment | LMS — online modules |
| New hires | At onboarding | Within first 5 working days | LMS + in-person briefing |
| Contractors | At engagement start | Before system access granted | LMS |

**Required module topics:**
- Information security fundamentals and policy overview
- Phishing and social engineering recognition
- Password hygiene and MFA usage
- Data classification and handling
- Acceptable use of systems and devices
- Incident reporting — what, when, and how
- Physical security and clean desk
- Remote work security

### 3.2 Role-Based Specialized Training

Personnel in higher-risk roles receive additional training beyond the general curriculum:

| Role | Additional Training | Frequency |
|:---|:---|:---:|
| Developers / Engineers | Secure coding, OWASP Top 10, SAST/DAST tooling | Annual + on new framework adoption |
| Finance / Accounts Payable | BEC/fraud awareness, wire transfer controls | Annual |
| HR / People Ops | Data handling for personnel records, background check procedures | Annual |
| IT Administrators | Privileged access management, hardening standards | Annual |
| Executives | Spearphishing, social engineering, crisis decision-making | Annual |
| Security Team | Threat intelligence, incident handling, red team tactics | Ongoing |
| Third-party with privileged access | Tailored to access scope | Before access + annual |

### 3.3 Phishing Simulation Program

[ORGANIZATION] conducts regular phishing simulations to measure and improve employee resilience:

| Metric | Green | Yellow | Red |
|:---|:---:|:---:|:---:|
| Click rate | ≤5% | 6–15% | >15% |
| Reporting rate | ≥50% | 25–49% | <25% |

**Process:**
- Simulations are launched at least monthly
- Users who click are immediately shown educational content (teachable moment)
- Users who click three times within 6 months complete mandatory remedial training
- Results are reported to CISO monthly and to the Risk Committee quarterly

### 3.4 Incident-Triggered Training

Mandatory remedial training is assigned when:
- An employee clicks a simulated phishing email three or more times in 6 months
- An employee is involved in a security incident due to policy non-compliance
- An employee fails a random security awareness assessment

---

## 4. Awareness Program Activities

In addition to formal training, [ORGANIZATION] maintains an ongoing awareness program including:

| Activity | Frequency |
|:---|:---:|
| Security newsletter / threat briefing | Monthly |
| Security tip of the week (email/Slack/intranet) | Weekly |
| Annual Security Awareness Month (October) | Annual |
| Threat-specific bulletins (e.g., tax season phishing alert) | As needed |
| "Seen something, say something" reporting campaign | Ongoing |
| Security Q&A / Ask the CISO sessions | Quarterly |

---

## 5. Completion Tracking and Compliance

- Training completion is tracked via the Learning Management System (LMS)
- HR and Security review completion rates monthly
- Non-completion triggers escalation:
  - 14 days overdue: automated reminder
  - 30 days overdue: manager notification
  - 45 days overdue: HR escalation + potential access restriction
- Completion rates are reported to the Risk Committee quarterly

**Minimum acceptable completion rate:** 98% of all in-scope personnel

---

## 6. Training Content Management

- Training content is reviewed and updated annually
- Major threat developments trigger out-of-cycle content updates
- Content must be available in languages appropriate for the workforce
- The CISO approves all training content before deployment

---

## 7. Exceptions

Exceptions (e.g., extended leave, specific role exclusions) must be submitted to HR and approved by the CISO. Exceptions do not remove the training requirement — they defer it with a defined completion date.

---

## 8. Policy Review

This policy shall be reviewed annually and updated following significant changes to the threat landscape, workforce composition, or regulatory environment.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
