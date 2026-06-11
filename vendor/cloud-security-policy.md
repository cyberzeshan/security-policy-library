# Cloud Security Policy

| Field | Value |
|:---|:---|
| Policy ID | VND-CLD-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.23 · NIST CSF 2.0 PR.PS · CIS Controls v8 Ctrl.4 |

---

## 1. Purpose

This policy establishes security requirements for [ORGANIZATION]'s use of cloud computing services — including IaaS, PaaS, and SaaS. Cloud environments introduce unique security challenges (shared responsibility, rapid elasticity, internet exposure) that require specific controls beyond traditional on-premises standards.

---

## 2. Scope

Applies to all cloud services used by [ORGANIZATION], including:
- Public cloud providers (AWS, Azure, GCP, etc.)
- SaaS applications (Salesforce, Slack, GitHub, etc.)
- Developer tools and CI/CD platforms
- Cloud-based data storage and analytics platforms

---

## 3. Cloud Service Approval

### 3.1 Approved Cloud Services

[ORGANIZATION] maintains an approved cloud service catalogue. Personnel must use only approved services for organizational work.

### 3.2 New Cloud Service Request

Before using a new cloud service:
1. Business owner submits a Cloud Service Request to IT Security
2. Security team assesses the service per the Vendor Assessment Policy (VND-VSA-001)
3. IT reviews integration requirements (SSO, logging, data handling)
4. CISO approves services that will handle Confidential or Restricted data
5. Approved services are added to the catalogue; unapproved services are blocked

**Shadow IT** — using unapproved cloud services for organizational data — is prohibited and subject to disciplinary action.

---

## 4. Shared Responsibility Model

Cloud security is a shared responsibility between [ORGANIZATION] and the cloud provider:

| Layer | AWS / Azure / GCP Responsible | [ORGANIZATION] Responsible |
|:---|:---:|:---:|
| Physical infrastructure | ✅ | — |
| Hypervisor / virtualization | ✅ | — |
| Network infrastructure | ✅ | — |
| OS on managed services | ✅ | — |
| OS on IaaS (EC2, VM) | — | ✅ |
| Application | — | ✅ |
| Data (encryption, classification) | — | ✅ |
| Identity and access management | — | ✅ |
| Network configuration (VPC, SGs) | — | ✅ |
| Logging and monitoring | Partially | ✅ |

**[ORGANIZATION] is always responsible for data, identity, and configuration — regardless of the cloud model used.**

---

## 5. Identity and Access Management (Cloud IAM)

- All cloud accounts and resources must be managed via centralized IAM
- The principle of least privilege applies to all cloud IAM roles and policies
- Human access to cloud environments must use SSO federated identity — no standalone cloud console accounts
- MFA is required for all cloud console access
- Cloud root / owner accounts must not be used for day-to-day operations; root credentials must be secured in PAM with MFA + hardware key
- IAM roles must be reviewed monthly for overprivilege (IAM Access Analyzer or equivalent)
- Wildcard permissions (`*` actions on `*` resources) are prohibited except in explicitly justified and approved cases

---

## 6. Network Security

- Cloud networks must use Virtual Private Clouds (VPCs) or equivalent network isolation
- Security groups and network ACLs must follow default-deny: only required ports and protocols are open
- No resources should be publicly accessible unless explicitly required and approved
- Internet-facing resources must be protected by a WAF
- Cloud environments must be connected to the corporate network via encrypted tunnel (VPN or Direct Connect/ExpressRoute) for administrative access
- Unused cloud network resources (open ports, unused security groups) must be removed

---

## 7. Data Security

- All data stored in cloud environments must be encrypted at rest using provider-managed keys (minimum) or customer-managed keys (CMK) for Restricted data
- All cloud storage buckets, databases, and object stores must have public access blocked by default
- [ORGANIZATION]-managed encryption keys must be stored in the cloud provider's Key Management Service (KMS) or equivalent — not in application code or configuration
- Cloud data stores containing Confidential or Restricted data must have access logging enabled
- Cloud backups must be encrypted and stored in a separate account or region from production

---

## 8. Configuration Management

- All cloud infrastructure must be provisioned via Infrastructure-as-Code (IaC) — manual console provisioning of production resources is prohibited
- IaC code must be security-scanned (Checkov, tfsec, or equivalent) in the CI/CD pipeline before deployment
- Cloud Security Posture Management (CSPM) must be deployed across all cloud accounts
- CSPM findings rated Critical or High must be remediated within the SLA defined in the Vulnerability Management Policy (OPS-VM-001)
- Cloud configuration baselines (CIS Cloud Benchmarks or equivalent) must be applied and drift must be detected and alerted

---

## 9. Logging and Monitoring

All cloud accounts must have the following logging enabled:

| Log Source | Requirement |
|:---|:---|
| Cloud audit logs (CloudTrail / Azure Monitor / GCP Audit) | Enabled in all accounts/regions; forwarded to SIEM |
| VPC Flow Logs / Network Watcher | Enabled for all VPCs |
| Storage access logs (S3 / Blob / GCS) | Enabled for buckets containing Confidential+ data |
| Database activity logs | Enabled for all production databases |
| IAM activity logs | Enabled; alerts on root account use, policy changes |

Logs must be forwarded to the central SIEM per the Logging and Monitoring Policy (OPS-LM-001).

---

## 10. Container and Serverless Security

- Container images must be scanned for vulnerabilities before deployment (Trivy, Grype, or equivalent)
- Containers must not run as root unless technically unavoidable
- Container registries must be private; no public image repositories for organizational images
- Serverless functions must follow least-privilege IAM; execution roles must not have admin permissions
- Secrets must not be embedded in container images or environment variables — use secrets manager integration

---

## 11. SaaS Application Security

For each approved SaaS application handling Confidential or Restricted data:
- SSO integration is required (no standalone username/password accounts)
- MFA is required
- Admin accounts are limited to named individuals with documented justification
- Data export and sharing settings must be reviewed and tightened to organizational requirements
- Activity logging must be enabled and forwarded to SIEM where technically feasible

---

## 12. Cloud Account Governance

- All cloud accounts must be enrolled in the organization's cloud management platform (AWS Organizations, Azure Management Groups, GCP Organization)
- Personal or individual cloud accounts must not be used for organizational workloads
- Cloud spend and resource usage must be monitored; unexpected resource creation may indicate a compromised account
- Cloud accounts used for development must be isolated from production accounts

---

## 13. Exceptions

Exceptions require CISO approval via the Security Exception Policy (GOV-EXC-001). No exception is permitted to the requirements for MFA on cloud console access or encryption of Restricted data.

---

## 14. Policy Review

Annual review, or following significant changes to the cloud environment, a cloud-related security incident, or new cloud service adoption.

---

*Policy Owner: CISO | Approved by: [Executive Sponsor] | Classification: Internal*
