# Analyst Risk Summary

Fictional FAS-01 scenario as of November 30, 2026.

Initial R-001/002/003 score 20: excess access and boundary weaknesses expand compromise impact. R-004 scores 15: missing events delay detection. R-005 scores 12: recovery uncertainty disrupts administrative operations; impact 4 reflects mission assumptions, not lesser importance of availability. See [risk scoring](risk-scoring.md) and [register](risk-register.csv).

| Risk | Established | Not established |
|---|---|---|
| R-001 | 2/12 access exceptions corrected | Recurring review, broader scope |
| R-002 | MFA bypass/stale review; approval missing | Correction and broader privilege governance |
| R-003 | Unapproved rule and fictional gateway flaw | Runtime enforcement, other paths, remediation |
| R-004 | Four-source retest and October review | November evidence and broader detection |
| R-005 | Payroll sample passes 4h/10h vs 8h/24h objectives | Other systems and recurrence |

All five risks remain open. POAM-001/004/005 closed only for scoped conditions. R-005 provisional scoped estimate 8 (Low), likelihood reduced after sample restore, impact unchanged. No other residual score or acceptance. [SAR](../05-authorization/assessment-report.md).
