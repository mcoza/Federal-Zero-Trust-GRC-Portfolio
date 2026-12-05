# Federal Zero Trust GRC Portfolio

**Federal RMF support · Risk assessment · Control testing · Evidence review · Remediation**

This repo started as my graduate cybersecurity capstone, rebuilt around a fictional civilian federal administrative system (FAS-01). The five risks remain the organizing principle. All records are synthetic; no live scans, tests, actual agency assessment, full baseline compliance or production authorization is claimed.

## Snapshot — 2026-11-30
- Five risk areas: user access, privileged access, segmentation/remote access, logging, recovery.
- Five representative domain assessments and a supporting configuration/vulnerability review with a bounded STIG benchmark example.
- Six corrective actions: three closed, three open and overdue.
- Proposed Moderate categorization, baseline context, scoped SSP/SAP/SAR and two monitoring periods.
- One provisional scoped post-treatment risk estimate; no formal acceptance.

## Five-minute reviewer path
1. [Executive Risk View](02-risk-and-controls/executive-risk-view.md)
2. [System Categorization](01-context-and-governance/system-categorization.md) and [Baseline Selection](02-risk-and-controls/baseline-selection.md)
3. [Assessment Report](05-authorization/assessment-report.md) — results across all risk areas
4. [Source Evidence](03-assessment-and-evidence/source-evidence.md) and [Domain Workpapers](03-assessment-and-evidence/domain-assessments.md)
5. [POA&M](04-remediation-and-validation/remediation-tracker.csv) and [Monitoring](06-continuous-monitoring/monitoring.md)

## Explore
| Area | Artifacts |
|---|---|
| Context and governance | [Overview](01-context-and-governance/project-overview.md), [Context](01-context-and-governance/system-context.md), [Categorization](01-context-and-governance/system-categorization.md), [Policy](01-context-and-governance/security-policy.md), [RACI](01-context-and-governance/responsibility-matrix.md) |
| Risk and controls | [Register](02-risk-and-controls/risk-register.csv), [Scoring](02-risk-and-controls/risk-scoring.md), [Analyst summary](02-risk-and-controls/risk-summary.md), [Executive view](02-risk-and-controls/executive-risk-view.md), [Mapping](02-risk-and-controls/control-mapping.csv), [Notes](02-risk-and-controls/control-mapping-notes.md), [Baseline](02-risk-and-controls/baseline-selection.md) |
| Assessment and evidence | [Evidence plan](03-assessment-and-evidence/evidence-review.csv), [Source evidence](03-assessment-and-evidence/source-evidence.md), [Access review](03-assessment-and-evidence/access-control-review.md), [Access workpaper](03-assessment-and-evidence/access-review-workpaper.md), [Derived worksheet](03-assessment-and-evidence/access-review.csv), [Other domains and technical review](03-assessment-and-evidence/domain-assessments.md) |
| Remediation | [Process](04-remediation-and-validation/remediation-process.md), [Tracker](04-remediation-and-validation/remediation-tracker.csv), [Retest](04-remediation-and-validation/access-retest.csv), [Validation](04-remediation-and-validation/remediation-validation.md) |
| Authorization support | [SSP](05-authorization/system-security-plan.md), [SAP](05-authorization/assessment-plan.md), [SAR and readiness](05-authorization/assessment-report.md) |
| Monitoring | [Plan and results](06-continuous-monitoring/monitoring.md) |

System context → categorization → baseline/selected controls → risk/implementation → evidence → assessment → finding → remediation → retest → reporting → authorization readiness → monitoring. Closed findings do not close broader risk or establish full control satisfaction. AO retains formal acceptance/authorization authority.

References: [SP 800-37](https://csrc.nist.gov/pubs/sp/800/37/r2/final), [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final), [SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/final), [SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final), [SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final), SP 1308, SP 800-207 and CISA Zero Trust Maturity Model.
