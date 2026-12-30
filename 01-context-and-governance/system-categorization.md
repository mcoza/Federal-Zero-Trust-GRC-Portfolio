# System categorization and boundary

Draft categorization for Federal Administrative Services (FAS-01), August 25, 2026.

Fictional civilian, unclassified, non-national-security payroll, personnel and administrative system. Boundary: local business apps, user/admin/server zones, data resources, VPN gateway, DMZ, firewall, logging connectors and backup components. Enterprise identity, central SIEM and facility security are assumed external shared services; local configurations remain in scope. Inheritance is proposed, not verified. See [logical context](system-context.md).

Assume no life-safety or classified function. A one-business-day outage causes serious but not catastrophic disruption. Illustrative information types and scenario-adjusted ratings use SP 800-60 methodology, not official provisional ratings.

| Information type | C | I | A | Impact rationale |
|---|---|---|---|---|
| Payroll/expenses | Moderate | Moderate | Moderate | Disclosure, altered payments or missed payroll seriously harm operations/personnel |
| Personnel records | Moderate | Moderate | Moderate | PII disclosure, inaccurate records or unavailable personnel service |
| Routine administrative reporting | Low | Moderate | Low | Limited disclosure/outage; materially incorrect decisions |
| System/security management | Moderate | Moderate | Moderate | Configuration or audit compromise impairs security |

High-water mark: **SC FAS-01 = {(confidentiality, MODERATE), (integrity, MODERATE), (availability, MODERATE)}.** Overall Moderate. This is separate from the 5×5 risk model. Confirm mission dependencies, privacy requirements and impact assumptions with the System Owner and appropriate categorization authority. No actual approval.

References: [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final), [SP 800-60](https://csrc.nist.gov/pubs/sp/800/60/v1/r1/final), [SP 800-37](https://csrc.nist.gov/pubs/sp/800/37/r2/final).
