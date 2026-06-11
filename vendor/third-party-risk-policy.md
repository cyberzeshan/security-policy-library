# Third-Party Risk Management Policy

| Field | Value |
|:---|:---|
| Policy ID | VND-TPR-001 |
| Version | 2.0 |
| Classification | Internal |
| Owner | Chief Information Security Officer (CISO) / VP Risk |
| Last Reviewed | [DATE] |
| Next Review | [DATE + 12 months] |
| Framework Mapping | ISO 27001:2022 A.5.19–5.22 · NIST CSF 2.0 GV.SC · CIS Controls v8 Ctrl.15 |

---

## 1. Purpose

Third parties with access to [ORGANIZATION]'s systems or data extend our attack surface. This policy establishes requirements for identifying, assessing, managing, and monitoring the security risks posed by vendors, suppliers, and other third-party relationships throughout the engagement lifecycle.

---

## 2. Scope

Applies to all third-party relationships where the vendor:
- Accesses, processes, stores, or transmits [ORGANIZATION] data (any classification)
- Has network or system access to [ORGANIZATION] infrastructure
- Provides software or services integrated into [ORGANIZATION] operations
- Provides managed services or outsourced functions

---

## 3. Vendor Tiering

All vendors in scope are tiered by risk:

| Tier | Criteria | Assessment Requirement |
|:---:|:---|:---|
| **Tier 1 — Critical** | Accesses Restricted data; provides critical business services; has privileged or broad system access | Full security assessment; annual reassessment |
| **Tier 2 — High** | Accesses Confidential data; provides significant operational services | Standard questionnaire; annual reassessment |
| **Tier 3 — Standard** | Access to Internal data only; limited operational impact | Abbreviated questionnaire; biennial reassessment |
| **Tier 4 — Low** | No data access; no system access; commodity vendor | Self-attestation; no formal assessment |

---

## 4. Vendor Lifecycle Requirements

### 4.1 Pre-Engagement (Before Contract Signature)

- Business owner submits a vendor onboarding request to the Security / Risk team
- Security team assigns a tier based on the engagement scope
- Security assessment is completed per the tier requirements (see Vendor Assessment Policy VND-VSA-001)
- Assessment must be completed **before** the vendor is granted any access to systems or data
- Critical findings from the assessment are resolved or formally accepted before engagement proceeds

### 4.2 Contracting

The following security terms must be included in all Tier 1 and 2 vendor contracts. Tier 3 requires minimum data handling provisions:

**Mandatory contract clauses (Tier 1 & 2):**
- Data protection obligations aligned to [ORGANIZATION]'s classification requirements
- Encryption standards for data at rest and in transit
- Incident notification obligation: vendor must notify [ORGANIZATION] within **24 hours** of a security incident affecting [ORGANIZATION] data
- Right to audit: [ORGANIZATION] may request evidence of security controls or conduct on-site audits with reasonable notice
- Sub-processor restrictions: vendor must obtain approval before engaging sub-processors with access to [ORGANIZATION] data
- Data return and destruction obligations upon contract termination
- Compliance with applicable data protection laws (GDPR, CCPA, etc.)
- Data Processing Agreement (DPA) for any processing of personal data

### 4.3 Onboarding Access Provisioning

- Vendor access is provisioned only after contract signature and security assessment completion
- Access is scoped to the minimum required for the engagement
- All vendor access uses individual, named accounts — no shared vendor accounts
- Vendor access is time-limited and tied to the contract period
- Privileged vendor access is managed through the PAM solution with session recording

### 4.4 Ongoing Monitoring

| Activity | Tier 1 | Tier 2 | Tier 3 |
|:---|:---:|:---:|:---:|
| Annual reassessment | ✅ | ✅ | Biennial |
| SOC 2 / ISO 27001 certificate review | Annual | Annual | On request |
| Security questionnaire update | Annual | Annual | Biennial |
| Continuous threat monitoring (vendor breach news) | ✅ | ✅ | — |
| Access review | Quarterly | Quarterly | Semi-annual |

### 4.5 Offboarding

Upon contract termination:
- All vendor access is revoked on the contract end date (or earlier if engagement ends early)
- Vendor must return or destroy all [ORGANIZATION] data within **30 days** and provide written confirmation
- Final access review is documented
- Vendor record is archived in the TPRM system

---

## 5. Sub-Processor Management

Tier 1 and 2 vendors must:
- Disclose all sub-processors with access to [ORGANIZATION] data at contract start
- Notify [ORGANIZATION] before adding or changing sub-processors
- Impose equivalent security obligations on sub-processors
- Remain accountable to [ORGANIZATION] for sub-processor security failures

---

## 6. Vendor Incident Response

If a vendor experiences a security incident affecting [ORGANIZATION] data:
- Vendor must notify [ORGANIZATION] within **24 hours** (contractual obligation)
- [ORGANIZATION] CISO and Legal are notified immediately
- [ORGANIZATION]'s Incident Response process (IR-POL-001) is activated
- [ORGANIZATION] retains the right to terminate access immediately pending investigation
- Breach notification obligations are evaluated per IR-BN-001

---

## 7. Concentration Risk

The CISO reviews vendor concentration risk annually — identifying where critical dependence on a single vendor creates unacceptable business risk. Concentration risk findings are reported to the Risk Committee with recommended mitigations.

---

## 8. TPRM Program Governance

| Metric | Target |
|:---:|:---|
| Tier 1 vendors with current assessment | 100% |
| Tier 1/2 vendors with signed DPA | 100% |
| Vendor high/critical findings open > 90 days | 0 |
| Vendors without active contract | 0 |

---

## 9. Policy Review

Annual review, or following a third-party security incident or significant change to the vendor landscape.

---

*Policy Owner: CISO / VP Risk | Approved by: [Executive Sponsor] | Classification: Internal*
