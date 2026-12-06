# System context

This view shows the logical relationships and trust boundaries in FAS-01 relevant to the five risks, rather than a device-level topology.

```mermaid
flowchart TD
    Remote["Remote users"] --> VPN["Remote access / VPN"]
    VPN --> UserZone["User zone"]
    Internal["Internal users"] --> UserZone
    UserZone --> Apps["Business applications"]
    UserZone --> Servers["Application servers"]
    Apps --> Servers
    Servers --> Data["File / data resources"]
    Admins["Privileged administrators"] --> AdminZone["Administrative zone"]
    Admins --> Systems["Internal systems"]
    AdminZone --> Systems
    Critical["Critical systems and security devices"] --> SIEM["SIEM / logging"]
    Protected["Critical systems and data"] --> Backup["Backup / recovery"]
    External["External-facing services"] --> DMZ["DMZ"]
```

## Risks and architecture

| Risk | Main area in the context view | What can go wrong |
|---|---|---|
| R-001 Excessive user access | Users, business applications, file/data resources | A user can reach or change more than the approved role requires |
| R-002 Privileged access governance | Privileged admins and administrative paths | Excessive or poorly governed admin access increases the impact of misuse or compromise |
| R-003 Insufficient network segmentation | User, admin, remote access, server, and DMZ boundaries | A compromised account or endpoint can move into systems that should be isolated |
| R-004 Incomplete SIEM/logging coverage | SIEM and the systems that should send it security events | Important activity may not be available for detection or investigation |
| R-005 Unvalidated backup and restore | Backup/recovery systems and protected data | Backups may exist without enough evidence that selected data can actually be restored |

Identity covers user and privileged access; Networks covers segmentation and remote paths; Visibility and Analytics covers logging; Governance spans policy, risk, evidence and remediation.

See [categorization](system-categorization.md) for the authorization boundary and shared services, and [risk register](../02-risk-and-controls/risk-register.csv) for risk statements and treatments.
