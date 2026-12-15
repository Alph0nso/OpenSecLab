# Enterprise Communication Policy

**Status: proposed intent.** All inter-zone traffic traverses OPNsense and is denied unless a row below or a reviewed application requirement permits it. Firewall rules are stateful. The exact protocol/port for application, database, directory, SIEM agent, and backup flows must be fixed to the selected product and recorded before implementation.

## Approved baseline flows

| Source | Destination | Service / purpose | Policy |
|---|---|---|---|
| Internet | DMZ reverse proxy/load balancer | HTTPS to published virtual IP only | Allow narrowly; no direct access to WEB/APP/DATA |
| USER-VPN | Approved application entry point | User application access | Allow only named services; no general subnet access |
| ADMIN-VPN | PAW in MGMT | Privileged remote administration entry | Allow only with MFA and restricted source policy; no direct server access |
| USERS / CORP-WIFI | CORE DNS and time | DNS, NTP | Allow only required internal resolvers/time service |
| USERS / CORP-WIFI | WEB or approved app frontend | HTTPS | Allow named application endpoints |
| DEV | Development services | Build/test endpoints | Allow only named hosts and service ports |
| DMZ reverse proxy | WEB | Published application backend | Allow only configured backend service ports |
| WEB | APP | Business/API traffic | Allow only named application endpoints and ports |
| APP | DATA | Database protocol | Allow only approved app hosts to the selected database port |
| CORE | Directory clients/servers | Authentication, DNS, time, policy, directory replication | Allow the selected directory platform's documented ports and endpoints only |
| Clients in each dynamic VLAN | Local DHCP service / relay | DHCP address assignment | Allow only where a scope is configured; DHCP relay must be separately configured and tested |
| Managed endpoints/servers | SOC local syslog collector | Security and audit events | Allow approved log transport from known sources only |
| Managed endpoints/servers | Wazuh manager on a separate host (deferred) | Agent enrollment/events | Add only after the separate host and routed path are defined |
| Suricata sensor | SOC | Alert/event forwarding | Allow telemetry only; sensor has no transit role |
| MGMT PAW | Jump host / approved admin targets | Administrative protocols | Allow only named admin sources and targets; record each protocol |
| Jump host | Network devices and server management interfaces | SSH, HTTPS, RDP, or selected admin protocol | Allow only registered targets; deny all other MGMT-originated paths |
| APP / approved service hosts | Third-party API via egress control | HTTPS API access | Allow only required destinations and credentials scope |
| Approved internal hosts | BACKUP target | Backup data channel | Allow only documented schedules, sources, and service ports |
| GUEST | Internet | DNS and web egress | Allow internet-only; deny all private and lab prefixes |
| Any zone | Any other zone | Unlisted traffic | Deny and log selected security-relevant denies |

## Explicitly denied paths

- Internet directly to WEB, APP, DATA, CORE, MGMT, SOC, or BACKUP.
- DMZ to DATA, CORE administration, MGMT, or unrestricted internet egress.
- USERS or CORP-WIFI directly to DATA, MGMT, or SOC dashboards.
- DEV directly to production-like DATA or management interfaces unless a named development requirement is approved.
- USER-VPN to administrative networks or arbitrary internal subnets.
- ADMIN-VPN directly to servers or network devices, bypassing the PAW/jump path.
- GUEST to any private/lab address range.
- BACKUP-initiated administration to production systems except for a separately reviewed recovery workflow.

## Rule implementation requirements

1. Create aliases for zones, approved hosts, and service ports.
2. Place rules on the ingress interface and test both directions; stateful return traffic does not require a mirrored allow rule.
3. Keep inbound NAT and reverse-proxy rules scoped to the public service entry point.
4. Use separate VPN pools and policy for user and administrator sessions. Add MFA at the chosen identity/VPN integration point.
5. Restrict management UI access to the PAW or local console. Never expose firewall administration to WAN.
6. Record the product/version, port, source, destination, purpose, owner, and validation evidence for every exception.

## Validation record

For every allowed path, test the expected application connection. For every denied boundary, test a representative prohibited connection and verify the firewall log. At minimum test internet-to-DMZ versus internet-to-internal, DMZ-to-app versus DMZ-to-data, app-to-database versus user-to-database, user VPN versus admin VPN, guest isolation, PAW/jump restrictions, telemetry delivery, and backup isolation. Fill in actual results only after deployment.
