# Continuous monitoring plan and results

For FAS-01 under CA-7, the SSO coordinates monitoring and the System Owner is accountable. Scenario parameters, not universal federal mandates. Supplement [evidence plan](../03-assessment-and-evidence/evidence-review.csv).

| Area | Frequency | Evidence/trigger | Owner |
|---|---|---|---|
| User access | Quarterly/role change | Roster, roles, export and approvals; missing review/excess | IAM |
| Privileged | Quarterly/privilege change | MFA, approval, review; bypass/stale | Security/IAM |
| Network | After change/annual; open items monthly | Approved vs deployed rules; unapproved flows | Network |
| Logs | Monthly/source change | Four sources current within 24h; review | SOC |
| Recovery | Quarterly/major change | Restore sample, RTO/RPO | SysAdmin |
| Scan/config | Monthly/relevant change | Validate findings; 30-day high target | Network/SSO |
| POA&M | Monthly | Dates, owner, closure evidence, overdue escalation | SSO |

## Two reporting periods
| Measure | 2026-10-31 | 2026-11-30 |
|---|---|---|
| Tracked | 6 | 6 |
| Closed | 2 (001,004) | 3 (001,004,005) |
| Open | 4 (002,003,005,006) | 3 (002,003,006) |
| Overdue open | 2 (002,003) | 3 (002,003,006) |
| Access | 08-25 review; 09-08 retest | Quarterly review due 11-25 missing |
| Privileged | Bypass open | No retest |
| Logs | Four sources 10-13; review 10-31 | November records missing |
| Recovery | Restore proof missing | PAY-01 passes 11-12 |

[Source records](../03-assessment-and-evidence/source-evidence.md) and [tracker](../04-remediation-and-validation/remediation-tracker.csv). Do not count absent evidence as zero findings.

October CHG-102 onboarding affects AU-2/SI-4/AU-6; verify four sources and review, update SSP; no boundary change. November CHG-104 proposed firewall correction affects AC-4/SC-7/CM-3 and admin workflow; obtain approval, update baseline, validate connectivity. CHG-105 proposed patch affects RA-5/SI-2; require rescan. Neither deployed. Escalate 002/003/006, request approved revised dates and missing recurring evidence. No formal acceptance.
