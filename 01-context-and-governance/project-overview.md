# Project overview

FAS-01 is a fictional civilian federal administrative system supporting payroll, personnel records and business operations. The [system context](system-context.md) identifies users, applications, data, network boundaries and supporting services.

## Scope

| Risk | Security problem | Zero Trust relationship |
|---|---|---|
| R-001 | Excessive user access | Identity |
| R-002 | Weak privileged access governance | Identity |
| R-003 | Insufficient segmentation and remote access restrictions | Networks |
| R-004 | Incomplete SIEM/logging coverage | Visibility and Analytics |
| R-005 | Unvalidated backup and restore | Governance / resilience |

Each risk is traced through control selection, evidence, assessment, corrective action and current status. Governance spans all five; the Zero Trust references provide context, not maturity ratings.

## Federal context

| Reference | Use |
|---|---|
| NIST SP 800-53 Rev. 5 | Primary control catalog |
| FIPS 199 / SP 800-53B | Categorization and baseline |
| SP 800-37 Rev. 2 | RMF lifecycle and roles |
| SP 800-53A Rev. 5 | Assessment methods and objectives |
| SP 1308 | Risk Owner and Risk Action Owner accountability |
| SP 800-207 / CISA ZTMM | Zero Trust architecture and relationships |

The portfolio includes a proposed [categorization](system-categorization.md), [baseline](../02-risk-and-controls/baseline-selection.md), [SSP](../05-authorization/system-security-plan.md), [SAR](../05-authorization/assessment-report.md) and [monitoring](../06-continuous-monitoring/monitoring.md). It does not assess the full Moderate baseline or claim actual authorization.

## Accountability

The System Owner owns system-level risks; technical teams own treatment. The SSO coordinates risk, evidence and POA&M tracking; the Control Assessor evaluates controls and validates remediation; the AO retains formal authorization and risk acceptance authority. See [RACI](responsibility-matrix.md).
