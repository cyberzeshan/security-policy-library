# Logging and Monitoring Policy

| Field | Value |
|:---|:---|
| Policy ID | OPS-LM-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.15 · NIST CSF 2.0 DE.CM · CIS Controls v8 Ctrl.8 |

---

## 1. Purpose

This policy establishes requirements for the generation, collection, protection, and review of security logs across [ORGANIZATION]'s systems and infrastructure. Comprehensive logging is essential for detecting threats, investigating incidents, and meeting compliance obligations. Monitoring translates logs into actionable security intelligence.

---

## 2. Scope

Applies to all systems, applications, cloud services, and network devices that process or transmit [ORGANIZATION] data, and to the SOC team responsible for monitoring.

---

## 3. Logging Requirements

### 3.1 What Must Be Logged

Every in-scope system must log the following events at minimum:

**Authentication and Access:**
- Successful and failed login attempts
- MFA success, failure, and bypass events
- Account lockouts
- Privileged account usage
- Session creation and termination

**Data Access:**
- Access to Confidential and Restricted data (read, write, delete)
- Database query activity (for sensitive databases)
- File access on sensitive shares

**System and Configuration:**
- System start, shutdown, and restart
- Security control changes (firewall rules, IAM policies, security group changes)
- Software installation and removal
- User account creation, modification, and deletion
- Privilege escalation events

**Network:**
- Inbound and outbound connection attempts (accepted and denied)
- DNS queries (for threat hunting)
- VPN connection events

**Application:**
- Application errors and exceptions
- API authentication and authorization decisions
- Significant application events (payment processing, data export, admin actions)

### 3.2 Logging Standards

| Requirement | Standard |
|:---|:---|
| Log format | Structured (JSON or CEF preferred) |
| Timestamp | UTC; synchronized via NTP |
| Fields | User, source IP, destination, action, outcome, resource, timestamp |
| Completeness | No log truncation; log all events in scope |
| Integrity | Logs must be tamper-evident; write to SIEM or log aggregator, not solely local storage |

---

## 4. Log Retention

| Log Type | Online Retention | Archive Retention | Total |
|:---|:---:|:---:|:---:|
| Security event logs (SIEM) | 90 days | 12 months | 15 months |
| Authentication / IAM logs | 90 days | 24 months | 27 months |
| Privileged session recordings | 90 days | 12 months | 15 months |
| Firewall / network logs | 30 days | 12 months | 13 months |
| Application security logs | 90 days | 12 months | 15 months |
| Cloud audit logs | 90 days | 24 months | 27 months |
| Incident-related logs | Preserved indefinitely until case closure + 5 years | — | — |

Logs subject to a legal hold must be preserved indefinitely until the hold is lifted by Legal.

---

## 5. Log Protection

Logs must be protected from unauthorized access, modification, and deletion:

- Logs must be forwarded to a centralized, immutable SIEM or log aggregation platform
- Local logs alone do not satisfy this policy — central forwarding is mandatory
- Log storage must use write-once or append-only storage where feasible
- Log access is restricted to the SOC, Security team, and authorized auditors
- Any attempt to delete, modify, or disable logs is an unauthorized change treated as a security incident
- Log storage environments must be access-controlled and monitored

---

## 6. Monitoring Requirements

### 6.1 SOC Operations

[ORGANIZATION] maintains a Security Operations Center (SOC) with the following monitoring capabilities:

| Capability | Requirement |
|:---|:---|
| Coverage hours | 24/7/365 (internal SOC or managed MSSP) |
| SIEM | Deployed; all in-scope sources ingesting |
| Alert triage SLA | P1/P2 alerts: 15 minutes; P3: 4 hours; P4: 24 hours |
| Threat detection rules | Updated monthly with new TTPs from threat intelligence |
| UEBA | Deployed for insider threat and anomaly detection |

### 6.2 Minimum Detection Use Cases

The SIEM must include detection rules for the following at minimum:

| Use Case | Detection Method |
|:---|:---|
| Brute force / credential stuffing | Failed login threshold alerting |
| Impossible travel / anomalous login location | UEBA / geo-velocity analysis |
| Privileged account abuse | Privileged session outside working hours; unusual commands |
| Lateral movement | Internal port scanning; unusual internal connection patterns |
| Data exfiltration | Large outbound data transfers; DLP integration |
| Malware / C2 beaconing | Known IOCs; DNS / network traffic anomalies |
| Cloud misconfiguration changes | CSPM + CloudTrail / audit log integration |
| Account takeover | Login from new device + sensitive action within short window |

### 6.3 Alert Response SLAs

| Severity | SOC Acknowledgment | Initial Triage | Escalation |
|:---:|:---:|:---:|:---:|
| P1 — Critical | 15 minutes | 30 minutes | CISO within 1 hour |
| P2 — High | 30 minutes | 2 hours | Security Manager within 2 hours |
| P3 — Medium | 4 hours | 8 hours | Security Manager next business day |
| P4 — Low | 24 hours | 48 hours | Analyst team |

---

## 7. Log Review

In addition to real-time alerting:

| Review Activity | Frequency | Owner |
|:---|:---:|:---|
| Privileged account activity review | Weekly | Security / IAM |
| Failed authentication trend review | Weekly | SOC |
| Cloud audit log review | Weekly | Cloud SecEng |
| Firewall deny log review | Monthly | NetSec |
| SIEM rule effectiveness review | Monthly | SOC |
| Log coverage gap analysis | Quarterly | Security |

---

## 8. Exceptions

Exceptions (e.g., systems technically unable to forward logs) require CISO approval and compensating controls. No production system handling Confidential or Restricted data may be exempt from centralized log forwarding.

---

## 9. Policy Review

Annual review, or following a monitoring gap discovered during an incident, or changes to the SIEM/logging infrastructure.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
