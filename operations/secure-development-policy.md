# Secure Development Policy

| Field | Value |
|:---|:---|
| Policy ID | OPS-SD-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / CTO |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.8.25 · NIST CSF 2.0 PR.IP-02 · CIS Controls v8 Ctrl.16 |

---

## 1. Purpose

This policy establishes security requirements for the software development lifecycle (SDLC) at [ORGANIZATION]. Security must be integrated from design through deployment — not retrofitted after release. This approach reduces vulnerabilities in production software and lowers the cost of remediation.

---

## 2. Scope

Applies to all software developed, customized, or maintained by [ORGANIZATION], including:
- Internal applications and APIs
- Customer-facing products and services
- Internal tooling, scripts, and automation
- Integrations and configuration of third-party platforms
- AI/ML systems and data pipelines

---

## 3. Secure SDLC Phases

### Phase 1: Requirements and Design

- Security requirements must be identified and documented alongside functional requirements
- Threat modeling (STRIDE or equivalent) must be conducted for:
  - New applications or services
  - Major features handling Confidential or Restricted data
  - Architecture changes introducing new trust boundaries
- Security architecture review is required before implementation begins for high-risk components

### Phase 2: Development

**Mandatory coding standards:**

- Follow [ORGANIZATION]'s Secure Coding Guidelines (based on OWASP Top 10)
- All input must be validated on the server side — never trust client input
- Parameterized queries / prepared statements are required for all database interactions — string concatenation for SQL is prohibited
- All authentication and session management must use proven libraries — no custom cryptography or auth flows
- Secrets (API keys, credentials, certificates) must never be hardcoded in source code
- Secrets must be managed via the approved secrets management solution (HashiCorp Vault, AWS Secrets Manager, or equivalent)

**OWASP Top 10 Requirements:**

| Vulnerability | Required Mitigation |
|:---|:---|
| A01 Broken Access Control | Authorization checks on every endpoint; RBAC enforced server-side |
| A02 Cryptographic Failures | Use approved algorithms per Encryption Policy (DP-ENC-001) |
| A03 Injection | Parameterized queries; input validation; ORM use |
| A04 Insecure Design | Threat modeling; security requirements at design phase |
| A05 Security Misconfiguration | Hardening checklists; infrastructure-as-code scanning |
| A06 Vulnerable Components | SCA scanning; no known-vulnerable dependencies |
| A07 Authentication Failures | MFA; account lockout; secure session management |
| A08 Integrity Failures | Code signing; CI/CD pipeline integrity controls |
| A09 Logging Failures | Log all auth, access, and errors; no sensitive data in logs |
| A10 SSRF | Validate and restrict outbound HTTP; allowlist where possible |

### Phase 3: Testing

Security testing is mandatory before production deployment:

| Test Type | When Required | Tool Examples |
|:---|:---|:---|
| **SAST** (Static Application Security Testing) | Every pull request / merge | Semgrep, SonarQube, Checkmarx |
| **SCA** (Software Composition Analysis) | Every build | Dependabot, Snyk, OWASP Dependency-Check |
| **Secret scanning** | Every commit / PR | GitHub Advanced Security, truffleHog, gitleaks |
| **DAST** (Dynamic Application Security Testing) | Pre-release of new features | OWASP ZAP, Burp Suite |
| **Container image scanning** | Every image build | Trivy, Grype, Twistlock |
| **IaC scanning** | Every infrastructure PR | Checkov, tfsec, KICS |
| **Manual security code review** | High-risk components (auth, payments, PII handling) | Peer review by security-trained engineer |
| **Penetration test** | Major releases / annually | Third-party qualified tester |

**Security gate policy:** SAST findings rated Critical or High, and SCA findings with known exploits, must be resolved before a pull request can be merged. Exceptions require CISO approval.

### Phase 4: Deployment

- Production deployments must go through the change management process (OPS-CM-001)
- Infrastructure must be provisioned using Infrastructure-as-Code (IaC) with security scanning
- Production secrets must be injected at runtime from the secrets manager — never embedded in container images or deployment configs
- Least-privilege IAM roles must be used for all application service identities
- Default credentials on any component must be changed before production deployment

### Phase 5: Operations and Maintenance

- Vulnerabilities identified post-deployment are remediated per the Vulnerability Management Policy (OPS-VM-001)
- Application logs must be forwarded to the SIEM per the Logging and Monitoring Policy (OPS-LM-001)
- Third-party libraries are monitored for newly published CVEs via SCA tooling (automated alerts)
- Applications are re-threat-modeled after significant architecture changes

---

## 4. Developer Security Training

All developers must complete:
- Secure coding training (OWASP-based) at onboarding and annually
- Role-specific training on new frameworks, languages, or security tools adopted by the team
- Training on relevant findings from penetration tests and code reviews (shared learning)

---

## 5. Third-Party and Open-Source Components

- All third-party libraries and open-source components must be inventoried in the SCA tool
- Components with known Critical or High vulnerabilities must not be introduced without Security approval
- Licenses must be reviewed to ensure compatibility with [ORGANIZATION]'s commercial use requirements
- Abandoned or unmaintained packages (no commits in > 12 months for security-sensitive libraries) must be flagged for replacement

---

## 6. AI-Generated Code

Code generated by AI/LLM tools (GitHub Copilot, ChatGPT, etc.) is subject to the same security standards as human-written code. Developers are responsible for reviewing AI-generated code for security issues before committing.

---

## 7. Violations

Hardcoded secrets in source code, bypassing security gates, or deploying to production without required approvals are policy violations subject to disciplinary action and mandatory remediation.

---

## 8. Exceptions

Exceptions to security gate requirements require CISO approval via the Security Exception Policy (GOV-EXC-001), must document the risk, and must include a remediation timeline.

---

## 9. Policy Review

Annual review, or following a development-related security incident or significant changes to the tech stack or CI/CD pipeline.

---

*Policy Owner: CISO / CTO | Approved by: [Executive Sponsor] | Classification: Internal*
