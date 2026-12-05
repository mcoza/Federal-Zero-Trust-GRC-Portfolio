# Source evidence and scenario records

All records below and all linked CSVs are synthetic, not actual system exports, interviews, scans or tests. Source labels and dates model independent records. The existing access-review and access-retest CSVs are derived worksheets.

| ID | Source/custodian | Date |
|---|---|---|
| S-01 | [Approved role matrix](role-baseline.csv), IAM | 2026-08-20 |
| S-02 | [User roster](user-roster.csv), HR/IAM, all 12 scoped users | 2026-08-25 |
| S-03 | [Permissions export](access-export.csv), application admin | 2026-08-25 |
| S-04 | IAM exception register: U-008 temporary log-admin exception expired 07-31 and removed; no other exceptions in scoped register | 2026-08-25 |
| S-05 | System Owner-approved scenario criteria below | 2026-08-25 |
| S-06 | Technical owner observations below | dates per record |
| S-07 | Configuration/scan records below | 2026-10-15 |
| S-08 | Change/retest records below | dates per record |

A real assessment retains immutable original exports, collection method, date, source identity, scope, completeness reconciliation and secure evidence storage. Missing/stale/contradictory records are flagged, not presumed compliant.

## S-05 — Approved criteria
| ID | Risk | Requirement |
|---|---|---|
| Q-01 | R-002 | All three privileged accounts require MFA; no active bypass |
| Q-02 | R-002 | Named owner, current approval, quarterly review |
| Q-03 | R-003 | User→app TCP443 allow; user→admin deny; VPN→app TCP443 allow; DMZ→server deny; default deny |
| Q-04 | R-004 | Auth, firewall, endpoint, admin events ingested within 24h |
| Q-05 | R-004 | Monthly documented review of required sources |
| Q-06 | R-005 | Quarterly sample restore; payroll integrity, RTO 8h/RPO 24h |
| Q-07 | R-003 | Gateway rules match approved baseline; changes approved |
| Q-08 | R-003 | Monthly scan; high confirmed finding fixed within 30 days or approved exception |

## S-06 — Observed source records
| ID | Date | Object/source | Observation |
|---|---|---|---|
| OB-01 | 09-10 | A-101 IAM policy/auth log | MFA enforced; MFA event successful |
| OB-02 | 09-10 | A-102 IAM policy/auth log | MFA enforced; MFA event successful |
| OB-03 | 09-10 | A-103 IAM policy/auth log | Bypass enabled; password-only login succeeds |
| OB-04 | 09-10 | A-101/A-102 privileged register | Owners/approvals present; reviewed 08-20 |
| OB-05 | 09-10 | A-103 privileged register | Owner present; last review 04-15; approval not supplied |
| OB-06 | 09-15 | FW-01 firewall export | User→app TCP443 allow |
| OB-07 | 09-15 | FW-02 firewall export | User→admin TCP3389 allow; approval not supplied |
| OB-08 | 09-15 | FW-03 firewall export | VPN→app TCP443 allow |
| OB-09 | 09-15 | FW-04 firewall export | DMZ→server deny |
| OB-10 | 09-15 | FW-99 firewall export | Default deny |
| OB-11 | 09-30 | Auth SIEM summary | Last event 08:00Z same day |
| OB-12 | 09-30 | Firewall SIEM summary | Last event 08:05Z same day |
| OB-13 | 09-30 | Endpoint SIEM/collector | Last event 09-26; collector disabled |
| OB-14 | 09-30 | Admin SIEM summary | Source record not supplied |
| OB-15 | 09-30 | SOC review record | September review signed; endpoint gap noted; admin unverified |
| OB-16 | 10-05 | Backup job summary | Jobs successful; current restore record missing |
| OB-17 | 11-12 | Restore record RT-01 | PAY-01 backup 11-11 22:00Z; simulated loss 11-12 08:00Z; restored 12:00Z; checksum matches, application owner validation PASS |

All dates in 2026.

## S-07 — Technical review source records (2026-10-15)
| ID | Asset | Reported condition | Corroborating record |
|---|---|---|---|
| T-01 | VPN-GW-01 | Local baseline deviation FW-02 | OB-07 and Q-07; no approval supplied |
| T-02 | VPN-GW-01 | Synthetic authenticated scan High; missing fictional advisory LAB-2026-01 | Installed build 1.2; fictional fixed version 1.3; matching inventory |
| T-03 | APP-01 | Synthetic unauthenticated scan High; old banner | Authenticated inventory 1.3; patch record CHG-100 supports fixed version |
| T-04 | VPN-GW-01 | Local default-deny baseline check | OB-10 |

This is a local configuration baseline and fictional advisory, not a real STIG checklist or CVE.

## S-08 — Change/retest records
| ID | Date | Item | Action/status | Validation |
|---|---|---|---|---|
| CHG-101 | 09-08 | POAM-001 | Simulated IAM approval; excess permissions removed | Updated [access worksheet](../04-remediation-and-validation/access-retest.csv) matches S-01; no active exception |
| CHG-102 | 10-12 | POAM-004 | Simulated approved onboarding endpoint/admin | 10-13 09:00Z four sources current within 24h; October review recorded 10-31 |
| CHG-103 | 11-12 | POAM-005 | Simulated approved recovery test | OB-17: 4h elapsed, 10h data age, integrity and owner check pass |
| CHG-104 | 11-18 | POAM-003 | Proposed removal FW-02, approval pending | Not deployed; no retest |
| CHG-105 | 11-20 | POAM-006 | Proposed gateway patch, maintenance pending | Not deployed; no rescan |

Dates in 2026; no actual implementation represented.

## ST-01 — Optional benchmark evidence

Simulated APP-01, domain-joined Windows Server 2022, 2026-10-15: effective domain firewall profile Enabled=True; applied domain GPO firewall state On. This is fictional configuration evidence for the WNFWA-000001 training example only, not a real export or actual DoD requirement for FAS-01. No new risk or remediation item.
