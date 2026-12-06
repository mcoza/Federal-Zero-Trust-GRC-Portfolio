# Access control review

Assessment of R-001 against AC-6 on August 25, 2026, using the Examine method (SP 800-53A Rev. 5).

**Objective:** determine whether scoped users have privileges beyond approved roles. All 12 accounts in the available population were reviewed. AC-2 account lifecycle and AC-6(7) recurring review are not fully assessed.

Evidence and procedure: [source records](source-evidence.md), [derived worksheet](access-review.csv), [WP-AC6-001](access-review-workpaper.md). A pass requires observed access within the approved baseline or a documented active exception.

| Result | Count |
|---|---:|
| Accounts reviewed | 12 |
| Pass | 10 |
| Exceptions | 2 |

| Exception | Account | Approved access | Excess access |
|---|---|---|---|
| A-01 | U-005 Finance Analyst | View finance reports | Edit payroll records |
| A-02 | U-009 Support Analyst | Work help desk tickets | Administer servers |

**Other Than Satisfied** for the scoped least-privilege condition. No active exception supports either deviation.

POAM-001: remove excess access; confirm approvals and exceptions; retest both accounts and retain evidence. [Remediation validation](../04-remediation-and-validation/remediation-validation.md) supports closure of the scoped exceptions, not the broader risk.
