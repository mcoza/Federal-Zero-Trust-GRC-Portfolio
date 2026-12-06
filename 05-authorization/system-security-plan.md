# System security plan — scoped excerpt

Draft system security plan for FAS-01, November 30, 2026. Not approved.

System Owner accountable; SSO maintains; technical owners implement; assessor assesses; AO authorizes. [Boundary and categorization](../01-context-and-governance/system-categorization.md), [baseline](../02-risk-and-controls/baseline-selection.md), [policy](../01-context-and-governance/security-policy.md), [RACI](../01-context-and-governance/responsibility-matrix.md).

| Control | Scenario implementation / parameter | Owner | Known limitation |
|---|---|---|---|
| AC-6 / AC-6(7) | App roles; quarterly/role-change review | IAM | Two corrected exceptions; recurrence unproven |
| AC-2 / IA-2(1) | Shared identity MFA; local admin inventory and review | Security/IAM | Bypass/stale review open |
| AC-4 / SC-7 | Approved flows and default deny | Network | FW-02 open |
| AC-17 | VPN approved users and paths | Security/Network | One path reviewed; other paths/auth unassessed |
| AU-2 / AU-6 / SI-4 | Four required sources; monthly review | SOC | October passes; November missing |
| CP-9 / CP-9(2) / CP-10 | Backup jobs; quarterly sample; payroll RTO8h/RPO24h | SysAdmin | One sample passes |
| CM-2 / CM-3 | Approved configuration and change | Network | Unauthorized rule |
| RA-5 / SI-2 | Monthly scan; high findings 30 days or approved exception | Network/SSO | Gateway fix open |
| CA-5 / CA-7 | POA&M and periodic monitoring; assessor validates | SSO/assessor | Scoped only |

Implementation descriptions are scenario assumptions, not proof. [SAR](assessment-report.md), [POA&M](../04-remediation-and-validation/remediation-tracker.csv), [monitoring](../06-continuous-monitoring/monitoring.md). Full baseline, inventory, interconnections, privacy and common-control evidence are not included; required before formal authorization.
