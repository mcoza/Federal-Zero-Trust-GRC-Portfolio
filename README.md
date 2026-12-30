# Federal Zero Trust GRC Portfolio

**Federal RMF, risk analysis, control assessment and remediation**

Originally a graduate cybersecurity capstone, this case study models a fictional civilian federal administrative system (FAS-01). It follows five risks through the RMF lifecycle using NIST SP 800-53 Rev. 5.

All FAS-01 assessment records are synthetic. This is a scoped exercise, not a production assessment or ATO.

## Project approach

**Problem:** A federal system can have documented controls and corrective actions without sufficient evidence to support authorization or establish that mission risk is managed.

**Approach:** I start with mission impact and the system boundary, select a proposed baseline, then trace representative risks through control requirements, evidence, findings and retests. I keep authorization decisions separate from technical corrections.

[Analyst reasoning](analyst-reasoning.md) explains the key decisions, alternatives and evidence limits behind this case study.

### Why I tested payroll access

A [2024 audit in New South Wales, Australia](https://www.audit.nsw.gov.au/sites/default/files/documents/Final%20report%20-%20Internal%20controls%20and%20governance%202024.pdf#page=40 "Audit Office of New South Wales, Internal controls and governance 2024, p. 35") found gaps in access reviews at 8 of 26 agencies (31%). Some reviewers confirmed that accounts were valid without checking what users could do. I modeled a [finance analyst who could edit payroll](03-assessment-and-evidence/access-review-workpaper.md) despite needing only to view reports. I rated [excess access (R-001)](02-risk-and-controls/risk-register.csv) **Likely (4/5)** because reviewers in FAS-01 don’t consistently check permissions against job duties.

## At a glance — 2026-11-30

| Coverage | Results |
|---|---|
| Five risk domains | User access, privileged access, segmentation, logging, recovery |
| Assessment | Five domain assessments, configuration and vulnerability review, and one STIG example outside the civilian baseline |
| Corrective actions | 6 tracked: 3 closed, 3 open or overdue |
| RMF | Proposed Moderate categorization, baseline, SSP, SAP, SAR |
| Monitoring | Two reporting periods; one provisional scoped risk reassessment |

## Reviewer path

1. [Executive risk view](02-risk-and-controls/executive-risk-view.md) — priorities and status.
2. [Assessment report](05-authorization/assessment-report.md) — findings and authorization readiness.
3. [Domain workpapers](03-assessment-and-evidence/domain-assessments.md) and [source evidence](03-assessment-and-evidence/source-evidence.md) — how conclusions were reached.
4. [Remediation tracker](04-remediation-and-validation/remediation-tracker.csv) — ownership, closure and overdue items.

## Repository map

| Area | Supporting artifacts |
|---|---|
| [01 Governance](01-context-and-governance/) | [Overview](01-context-and-governance/project-overview.md), [system context](01-context-and-governance/system-context.md), [categorization](01-context-and-governance/system-categorization.md), [policy](01-context-and-governance/security-policy.md), [RACI](01-context-and-governance/responsibility-matrix.md) |
| [02 Risk and controls](02-risk-and-controls/) | [Register](02-risk-and-controls/risk-register.csv), [scoring](02-risk-and-controls/risk-scoring.md), [analysis](02-risk-and-controls/risk-summary.md), [mapping](02-risk-and-controls/control-mapping.csv), [mapping notes](02-risk-and-controls/control-mapping-notes.md), [baseline](02-risk-and-controls/baseline-selection.md) |
| [03 Assessment](03-assessment-and-evidence/) | [Evidence plan](03-assessment-and-evidence/evidence-review.csv), [access review](03-assessment-and-evidence/access-control-review.md), [access workpaper](03-assessment-and-evidence/access-review-workpaper.md), [derived worksheet](03-assessment-and-evidence/access-review.csv) |
| [04 Remediation](04-remediation-and-validation/) | [Process](04-remediation-and-validation/remediation-process.md), [retest](04-remediation-and-validation/access-retest.csv), [validation](04-remediation-and-validation/remediation-validation.md) |
| [05 Authorization](05-authorization/) | [SSP](05-authorization/system-security-plan.md), [SAP](05-authorization/assessment-plan.md), [SAR](05-authorization/assessment-report.md) |
| [06 Monitoring](06-continuous-monitoring/) | [Plan and results](06-continuous-monitoring/monitoring.md) |

System context → categorization → controls → evidence → assessment → remediation → authorization readiness → monitoring.

References: [SP 800-37](https://csrc.nist.gov/pubs/sp/800/37/r2/final), [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final), [SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/final), [SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final), [SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final), SP 1308, SP 800-207 and CISA Zero Trust Maturity Model.
