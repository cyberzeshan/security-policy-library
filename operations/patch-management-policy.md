# Patch Management Policy

| Field | Value |
|:---|:---|
| Policy ID | OPS-PM-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / IT Operations |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.8 · NIST CSF 2.0 PR.MA-01 · CIS Controls v8 Ctrl.7.4 |

---

## 1. Purpose

This policy establishes requirements for the timely identification, testing, and deployment of security patches across [ORGANIZATION]'s systems. Unpatched systems are among the most exploited attack vectors. Consistent, risk-prioritized patching reduces exposure to known vulnerabilities.

---

## 2. Scope

Applies to all systems requiring patch management, including:
- Operating systems (Windows, Linux, macOS)
- Applications and middleware
- Firmware (servers, network devices, IoT)
- Containers and container base images
- Cloud-managed services (where patching is a shared responsibility)
- Endpoints (workstations, laptops, mobile devices)

---

## 3. Patch Classification and SLAs

| Patch Type | Criteria | Deployment SLA |
|:---|:---|:---:|
| **Emergency / Zero-Day** | Actively exploited in the wild; CISA KEV listed | 48–72 hours |
| **Critical** | CVSS 9.0–10.0; remote code execution or privilege escalation | 7 days |
| **High** | CVSS 7.0–8.9 | 30 days |
| **Medium** | CVSS 4.0–6.9 | 90 days |
| **Low** | CVSS 0.1–3.9 | 180 days |
| **Informational / Enhancement** | No security impact | Next scheduled maintenance window |

---

## 4. Patching Process

### Step 1: Identification

- Security team monitors vendor advisories, CISA KEV, NVD, and vulnerability scanner output daily
- New patches are assessed for applicability to the asset inventory within 24 hours of publication for Critical/High

### Step 2: Prioritization

Patches are prioritized by:
1. Active exploitation status (KEV / threat intel)
2. CVSS score
3. Asset criticality (internet-facing > production > internal)
4. Exploitability (public PoC available)

### Step 3: Testing

- Critical and High patches are tested in a non-production environment before deployment where feasible
- Testing window: 24–48 hours for Critical; 5–7 days for High
- Emergency patches may bypass testing with CISO approval and enhanced monitoring post-deployment
- Testing must validate: patch applies successfully, system functions normally, no service disruption

### Step 4: Deployment

| Environment | Deployment Window |
|:---|:---|
| Non-production (dev/test) | Immediate — no change window required for Critical/High |
| Production (non-critical systems) | Standard change window with 24-hour notice |
| Production (critical systems) | Emergency change process with CISO + system owner sign-off |
| Internet-facing systems | Priority deployment; may use rolling update to minimize downtime |

### Step 5: Verification

- Post-patch vulnerability scan within 48 hours of deployment
- Confirmation that the CVE is no longer detected
- System functionality verified by system owner

### Step 6: Documentation

All patches must be documented in the change management system with:
- Patch identifier (CVE, KB, vendor advisory)
- Systems patched
- Date deployed
- Tester and deployer identity
- Post-patch verification status

---

## 5. Endpoint Patching

- Endpoints are patched via the corporate patch management tool (SCCM, Intune, Jamf, or equivalent)
- OS patches: deployed within SLA after testing
- Third-party application patches (browsers, PDF readers, Office): deployed within SLA
- Endpoints not connected to the corporate network must be patched within 48 hours of reconnection
- End-of-life OS versions on endpoints must be escalated to IT management for upgrade or decommission

---

## 6. Exceptions and Deferred Patches

When a patch cannot be applied within the SLA (e.g., compatibility issue, upcoming system decommission, legacy dependency):

- A formal exception is submitted via the Security Exception Policy (GOV-EXC-001)
- Compensating controls must be documented (network isolation, WAF rule, enhanced monitoring)
- Exception duration: maximum 90 days; CISO must approve any extension
- Exceptions for Critical/High patches on internet-facing systems require CISO + executive approval

---

## 7. End-of-Life (EOL) Systems

Systems running EOL software that can no longer receive vendor patches represent critical unmitigable risk:

- EOL software must be reported to the CISO immediately upon discovery
- A remediation plan (upgrade or decommission) must be created within 30 days
- EOL systems must be network-isolated and monitored with enhanced controls pending remediation
- No EOL system may remain in production without a formal CISO-approved exception and a defined decommission date

---

## 8. Reporting

Monthly patch compliance report to CISO and Risk Committee:

| Metric | Target |
|:---|:---:|
| Critical patch compliance (within SLA) | ≥ 98% |
| High patch compliance (within SLA) | ≥ 95% |
| Endpoints fully patched | ≥ 98% |
| EOL systems in production | 0 |
| Patch exceptions open | Report and trend |

---

## 9. Policy Review

Annual review, or following a patching-related incident or significant change to the technology estate.

---

*Policy Owner: CISO / IT Operations | Approved by: [Executive Sponsor] | Classification: Internal*
