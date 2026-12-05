# Security policy

| Document control | Value |
|---|---|
| Project | FAS-01 |
| Author | Mark C. |
| Version | 1.1 |
| Policy owner | System Security Officer (SSO) |
| Approval authority | System Owner |
| Effective date | 2026-08-25 |
| Review cycle | Annual or after major system change |

## Scope

Fictional federal system: internal, privileged and remote users; business apps, servers, file shares, admin systems, network infrastructure, SIEM, backup and DMZ.

## Requirements

| Area | Policy requirement | Responsible team |
|---|---|---|
| User access | Documented role requirements; least privilege; review quarterly and after significant role changes; remove unnecessary access | IAM |
| Privileged access | Separate privileged/standard accounts where applicable; MFA; monitor privileged activity through logging/SIEM; quarterly reviews | Security / IAM |
| Segmentation | Define user, server, admin, remote access, DMZ, logging and backup zones where applicable; deny inter-zone traffic by default; approve necessary flows with owner and logging where feasible | Network |
| Remote access | Approved authentication, authorized users and only required reachability | Security / Network |
| Logging | Log authentication, privileged activity, firewall, endpoint and admin events when technically feasible; monthly documented SIEM or other review | SOC |
| Recovery | Monitor backups; test restoration quarterly; retain results | SysAdmin |
| Configuration and vulnerabilities | Review configuration after changes and vulnerability findings monthly; confirmed high findings addressed within 30 days or approved exception | Network / SSO |

These frequencies and thresholds are scenario-specific, not universal federal requirements.

## Exceptions and oversight

Document business justification, affected requirement, System Owner approval, compensating control where applicable, review and expiration dates. Elevate formal residual-risk acceptance to the AO.

The SSO maintains policy, evidence, findings and remediation. System Owner remains accountable; Control Assessor evaluates evidence and validates corrections with required independence. See [RACI](responsibility-matrix.md).

Evidence types and schedules: [evidence plan](../03-assessment-and-evidence/evidence-review.csv). Review policy annually or after major identity, network, remote access, logging or recovery changes.
