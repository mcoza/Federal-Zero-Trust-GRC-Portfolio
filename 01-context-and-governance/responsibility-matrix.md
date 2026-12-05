# Responsibility matrix (RACI)

R = Responsible · A = Accountable · C = Consulted · I = Informed · A/R = both.

System Owner = Risk Owner; technical team = Risk Action Owner and default Remediation Owner unless reassigned. SSO coordinates governance; Control Assessor owns assessment/retest conclusions. AO retains formal authorization and system-level risk acceptance.

| Activity | AO | System Owner | SSO | Control Assessor | IAM | Security / IAM | Network | SOC | SysAdmin |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Maintain system risk register | I | A | R | C | C | C | C | C | C |
| Control mapping and evidence planning | I | A | R | C | C | C | C | C | C |
| Security policy maintenance | I | A | R | I | C | C | C | C | C |
| User access review | I | A | C | I | R | C | I | I | I |
| Privileged access governance | I | A | C | I | C | R | I | C | I |
| Network segmentation and remote access | I | A | C | I | I | C | R | C | I |
| Logging and SIEM coverage | I | A | C | I | I | C | C | R | I |
| Backup and restore testing | I | A | C | I | I | I | I | I | R |
| Control assessment | I | C | C | A/R | C | C | C | C | C |
| POA&M preparation and tracking | I | A | R | C | C | C | C | C | C |
| Remediation validation or retest | I | C | C | A/R | C | C | C | C | C |
| Authorization and system-level risk acceptance | A/R | C | C | C | I | I | I | I | I |

| Risk | Risk Action Owner / default Remediation Owner |
|---|---|
| R-001 | IAM Team |
| R-002 | Security / IAM Team |
| R-003 | Network Team |
| R-004 | SOC Team |
| R-005 | SysAdmin Team |

See [risk register](../02-risk-and-controls/risk-register.csv) and [POA&M](../04-remediation-and-validation/remediation-tracker.csv) for assignments.
