# Enterprise Network Zones

**Status:** Proposed. VLANs are logical zones carried by a managed or virtual Layer 2 switch. OPNsense provides the Layer 3 gateway and firewall policy. Final VLANs and routes must be validated on the selected hypervisor/switch.

| VLAN | Zone | Example subnet | Purpose and boundary |
|---:|---|---|---|
| 10 | USERS | `10.60.10.0/24` | Corporate wired endpoint access to approved services |
| 20 | DEV | `10.60.20.0/24` | Development/test endpoints, separated from production-like tiers |
| 30 | DMZ | `10.60.30.0/24` | Internet-facing reverse proxy, load balancer, optional WAF |
| 40 | WEB | `10.60.40.0/24` | Web tier; accepts requests only from approved DMZ front ends |
| 41 | APP | `10.60.41.0/24` | Application/business logic tier; explicit callers only |
| 50 | DATA | `10.60.50.0/24` | Databases and sensitive data services; app tier only by default |
| 60 | MGMT | `10.60.60.0/24` | Privileged access workstation, jump host, network management |
| 70 | SOC | `10.60.70.0/24` | Local syslog collection on this PC; Wazuh/SIEM deferred to a separate host |
| 80 | GUEST | `10.60.80.0/24` | Guest wireless; internet-only, isolated from internal zones |
| 90 | BACKUP | `10.60.90.0/24` | Backup target and recovery services with restricted initiation paths |
| 100 | CORE | `10.60.100.0/24` | Directory controllers, internal DNS, DHCP, NTP, and shared infrastructure |
| 110 | CORP-WIFI | `10.60.110.0/24` | Corporate wireless; authenticated access with policy comparable to user endpoints |
| — | USER-VPN | `10.60.200.0/24` | Remote user VPN pool; application access only |
| — | ADMIN-VPN | `10.60.201.0/24` | Separate remote administrator VPN pool; access to PAW path only |

All listed ranges are candidates within a reserved `10.60.0.0/16` lab block and must be checked against host, VPN, and cloud routes before use. Each VLAN gateway is proposed as `.1` on OPNsense. VPN pool routing and firewall rules are separate from VLAN interfaces.

## Zone requirements

- **DMZ:** terminate public connections at a reverse proxy/load balancer and optionally a WAF. Do not place the database or administrator interfaces here.
- **WEB, APP, DATA:** keep the tiers separate. Web-to-app and app-to-database are named service paths. Deny direct user, DMZ, and development access to DATA unless an explicitly scoped exercise needs it.
- **CORE:** use one authoritative directory approach. For a Windows enterprise lab, Active Directory Domain Services is the default candidate; FreeIPA is an alternative design, not a parallel domain by default. Keep at least two domain controllers as a resilience exercise only if host capacity allows.
- **MGMT:** use dedicated privileged endpoints and a jump host. Normal user and user-VPN networks cannot reach management interfaces.
- **SOC:** monitoring is a destination, not a transit network. This PC starts with a lightweight syslog collector; full Wazuh is deferred to a separate host. Telemetry ingress is narrow and dashboard access comes from approved management/analyst clients.
- **BACKUP:** restrict access to backup services and administration. Protect backup credentials separately; test restore rather than only backup job success.
- **GUEST:** internet-only policy; deny all private lab prefixes and management paths.
- **CORP-WIFI:** authenticate users/devices; do not bridge it to guest. A future NAC/802.1X exercise can be staged separately.

## Trust boundaries beyond VLANs

VLANs provide network separation, not identity or host trust. Apply host controls and application authentication within each zone. Treat the internet, remote VPN clients, cloud networks, SaaS providers, and third-party APIs as separate trust boundaries. A VPN tunnel provides encrypted transport, not automatic authorization to every internal subnet.
