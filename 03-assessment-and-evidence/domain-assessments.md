# Representative assessments across the risk domains

Simulated assessment of FAS-01 from August 25 to November 12, 2026. [Source evidence](source-evidence.md) and [SAP](../05-authorization/assessment-plan.md) identify criteria and objects. Examine is the method; no live tests or interviews. Questions paraphrase selected SP 800-53A objectives, not full determination statements.

## WP-IA-001 — Privileged access (R-002)
IA-2(1): MFA implemented for privileged accounts; AC-2: approval and review according to criteria. Compare Q-01/02 with OB-01–05; all three named accounts, 09-10.
A-101/102 pass. A-103 password-only login and bypass confirmed; review stale; approval missing (insufficient evidence, not proof approval never existed). Other Than Satisfied for MFA/review. F-002 / POAM-002 open; require corrected policy, current approval/review and auth evidence. Account separation and monitoring not assessed.

## WP-NET-001 — Network boundaries (R-003)
AC-4: enforce approved flows; SC-7 boundary protection; CM-3 approval. Compare Q-03/07 and OB-06–10; all five modeled rules, 09-15. FW-01/03/04/99 match. FW-02 allows user-zone RDP into admin zone against approved deny; approval missing. T-01 corroborates. Other Than Satisfied for scoped flow criteria. F-003 / POAM-003 open. CHG-104 proposed only; require approved change, export and authorized connectivity validation. Rule review does not prove runtime enforcement or all VPN paths.

## WP-LOG-001 — Logging (R-004)
AU-2 required events, SI-4 monitoring, AU-6 review. Compare Q-04/05 to OB-11–15; four sources 09-30 10:00Z. Auth/firewall current; endpoint absent with disabled collector; admin evidence missing. September review exists but coverage incomplete. Other Than Satisfied for scoped coverage; F-004 / POAM-004. CHG-102 four-source ingestion retest 10-13 and review 10-31 support scoped Satisfied and closure 10-31. November source evidence missing; no broader detection assurance.

## WP-REC-001 — Recovery (R-005)
CP-9(2) sampled restoration; CP-10 selected recovery objectives. Compare Q-06, OB-16/17 and CHG-103; one payroll sample. 10-05: successful backups but no restore proof; insufficient evidence, not a failed restore. F-005 / POAM-005 tracks missing proof. RT-01 11-12: 4h vs 8h RTO; 10h vs 24h RPO; integrity and owner validation pass. Scoped Satisfied; closed 11-12. Other systems and recurring effectiveness unverified.

## WP-TECH-001 — Configuration and vulnerability review
Compare Q-07/08, T-01–04 and corroborating records, 10-15. T-01 confirms existing FW-02 deviation; no duplicate POA&M. T-02 confirmed fictional missing gateway fix (version 1.2 vs 1.3): F-006 / POAM-006, Network owner, due 11-14; approved update and authenticated rescan required. T-03 false positive for this advisory: authenticated inventory and patch record supersede stale banner; retain rationale. T-04 default deny matches observed setting only. RA-5/SI-2 govern scan/fix review; CM-2/3 configuration. Gateway exposure relates to R-003 remote access but is not proof of failed segmentation. Scanner severity is not system risk. CHG-105 proposed only; overdue.
This civilian exercise does not claim DISA STIG applicability. For DoD work, identify actual platform, applicable STIG release/check ID, verify the result and document exceptions in approved tooling.

See [AC-6 workpaper](access-review-workpaper.md) for R-001 and [SAR](../05-authorization/assessment-report.md) for consolidated dispositions. These are representative conditions, not full control-family assessments.

### DoD STIG assessment example (outside the civilian baseline)

This example applies the published Windows Defender Firewall with Advanced Security STIG V2R2 to a hypothetical domain-joined Windows Server 2022 host (APP-01), using rule WNFWA-000001 / V-241989 / CAT II / CCI-001414 (AC-4). Synthetic record ST-01 in [source evidence](source-evidence.md) shows the domain profile enabled in the effective configuration and GPO. Disposition: Not a Finding for this one setting in the hypothetical overlay, not a full STIG assessment. If disabled, document the rule, asset, evidence and corrective owner; validate the updated effective policy before closure. In a real DoD environment obtain the currently approved release and verify applicability. [DISA V2R2 benchmark archive](https://dl.dod.cyber.mil/wp-content/uploads/stigs/zip/U_MS_Windows_Defender_Firewall_V2R2_STIG.zip); [published rule reference](https://www.tenable.com/audits/items/DISA_STIG_Windows_Defender_Firewall_v2r2.audit:ef772d1a1cf23d213985b7531f50d3e3).
