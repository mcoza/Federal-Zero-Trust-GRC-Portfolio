# Baseline selection and tailoring

FAS-01 | Proposed scenario baseline, 2026-08-25

[Categorization](../01-context-and-governance/system-categorization.md) supports the SP 800-53B Moderate baseline. Evaluate the privacy baseline with the privacy official; apply agency overlays, parameters and approved tailoring. The [control mapping](control-mapping.csv) represents a risk-driven assessment subset, not a complete baseline. Untested controls are not waived.

| Example | Allocation | Rationale |
|---|---|---|
| AC-6 / AC-6(7) | System-specific | Local roles and quarterly review |
| AC-2 / IA-2(1) | Hybrid | Shared identity MFA; local privileged enforcement and approvals |
| AC-4 / SC-7 / AC-17 | System-specific/hybrid | Approved network and remote-access paths |
| AU-2 / AU-6 / SI-4 | Hybrid | Local forwarding and shared SOC |
| CP-9 / CP-9(2) / CP-10 | System-specific | Backup and recovery procedures |
| CM-2 / CM-3 / RA-5 / SI-2 | System-specific/hybrid | Local configuration and fixes; shared scanner assumed |
| PE-2 | Proposed common control | Agency physical access; obtain common-control authorization evidence before inheritance credit |

Scenario parameters: quarterly access review and sampled restore; monthly logging and scan reviews; approved changes; high confirmed findings corrected within 30 days or approved exception. These are scenario choices, not federal-wide deadlines. No control removal, inheritance or tailoring is approved; no DoD or FedRAMP overlay presumed. Record proposed rationale and compensating controls in the plan and obtain approval.

Reference: [SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final).
