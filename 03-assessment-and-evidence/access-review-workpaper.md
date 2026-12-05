# Access review workpaper

| Field | Value |
|---|---|
| Workpaper | WP-AC6-001 |
| Risk / control | R-001 / AC-6 |
| Date / role | 2026-08-25 / simulated Control Assessor |
| Method | Examine (SP 800-53A Rev. 5) |
| Population / tested | 12 / 12 (100% of available dataset) |
| Conclusion | Other Than Satisfied, scoped condition |
| Remediation | POAM-001 |

## Objective and procedure

Scoped AC-6 determination question: does access remain within privileges necessary for approved tasks? AC-2 lifecycle and AC-6(7) recurring review are outside this test.

[Source evidence](source-evidence.md): S-01 approved role matrix, S-02 roster, S-03 permission export, S-04 exception register. All records are synthetic. [Access review CSV](access-review.csv) is the derived worksheet.

1. Reconcile S-02 and S-03 by account ID; verify 12 unique active accounts and 12 matching export rows.
2. Join roster roles to S-01; compare approved versus observed permissions.
3. Check S-04 for active exceptions; expired U-008 exception does not authorize current access.
4. Pass if observed permissions remain within approved or documented exception scope; record unsupported excess access.

All available records tested; no sampling uncertainty within this dataset. No inference to users outside it.

## Account-level results

| Account | Role | Approved access | Observed access | Result |
|---|---|---|---|---|
| U-001 | Finance Analyst | View finance reports | View finance reports | Pass |
| U-002 | HR Analyst | View employee records | View employee records | Pass |
| U-003 | Operations Analyst | View operations reports | View operations reports | Pass |
| U-004 | Support Analyst | Work help desk tickets | Work help desk tickets | Pass |
| U-005 | Finance Analyst | View finance reports | View finance reports; Edit payroll records | Exception A-01 |
| U-006 | Application Analyst | Use business applications | Use business applications | Pass |
| U-007 | Network Analyst | Review network configurations | Review network configurations | Pass |
| U-008 | Security Analyst | Review security alerts; Investigate SIEM events | Review security alerts; Investigate SIEM events | Pass |
| U-009 | Support Analyst | Work help desk tickets | Work help desk tickets; Administer servers | Exception A-02 |
| U-010 | Backup Operator | Run backups; Restore data | Run backups; Restore data | Pass |
| U-011 | Remote Support | Work help desk tickets; Connect to systems remotely | Work help desk tickets; Connect to systems remotely | Pass |
| U-012 | Application Analyst | Use business applications | Use business applications | Pass |

## Conclusion and follow-up

10 pass; 2 exceptions. A-01 U-005 can edit payroll records; A-02 U-009 can administer servers. Neither privilege is authorized by the scenario baseline or active exception register. Least privilege was not consistently applied across the reviewed population.

WP-AC6-001 → A-01/A-02 → POAM-001 → corrected permissions → [retest](../04-remediation-and-validation/access-retest.csv) → [validation](../04-remediation-and-validation/remediation-validation.md). Closure is limited to the two exceptions; broader R-001 remains open pending recurring evidence.
