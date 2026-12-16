# Enterprise IP Addressing Plan

**Status: proposed candidate ranges.** The proposed `10.60.0.0/16` block intentionally replaces the previous lab subnets in the target design. Do not deploy it until checking the host LAN, active VPNs, hypervisor networks, and any cloud VPC. If any overlap exists, renumber the block consistently before configuration.

## VLAN and gateway plan

| VLAN | Zone | Subnet | Proposed OPNsense gateway |
|---:|---|---|---|
| 10 | USERS | `10.60.10.0/24` | `10.60.10.1` |
| 20 | DEV | `10.60.20.0/24` | `10.60.20.1` |
| 30 | DMZ | `10.60.30.0/24` | `10.60.30.1` |
| 40 | WEB | `10.60.40.0/24` | `10.60.40.1` |
| 41 | APP | `10.60.41.0/24` | `10.60.41.1` |
| 50 | DATA | `10.60.50.0/24` | `10.60.50.1` |
| 60 | MGMT | `10.60.60.0/24` | `10.60.60.1` |
| 70 | SOC | `10.60.70.0/24` | `10.60.70.1` |
| 80 | GUEST | `10.60.80.0/24` | `10.60.80.1` |
| 90 | BACKUP | `10.60.90.0/24` | `10.60.90.1` |
| 100 | CORE | `10.60.100.0/24` | `10.60.100.1` |
| 110 | CORP-WIFI | `10.60.110.0/24` | `10.60.110.1` |
| — | USER-VPN | `10.60.200.0/24` | VPN endpoint / virtual interface |
| — | ADMIN-VPN | `10.60.201.0/24` | Separate VPN endpoint / virtual interface |

The firewall is planned as the gateway for every zone. Use `/24` subnets for clarity in the lab, not as a statement about production sizing. WAN addressing comes from the upstream lab network and is not included here.

## Address allocation convention

- `.1`: default gateway.
- `.2–.49`: fixed network/security infrastructure.
- `.50–.99`: fixed servers and services.
- `.100–.199`: DHCP pool when a scope is deliberately enabled.
- `.200–.239`: static/reserved endpoints.
- `.240–.254`: reserved for growth.

Create a real IPAM inventory before assigning hosts. Ensure static addresses and DHCP pools do not overlap. DHCP broadcasts are local to a VLAN; use a local scope or explicitly configure and test DHCP relay. Do not assume relay is enabled.

## Candidate service assignments

| Service | Zone | Candidate address |
|---|---|---|
| OPNsense gateways | Each VLAN | `.1` per subnet |
| Directory/DNS controllers | CORE | `.10`, `.11` if two controllers are deployed |
| DHCP/NTP service | CORE | `.20` (final role depends on chosen platform) |
| Privileged workstation | MGMT | `.10` |
| Jump host | MGMT | `.20` |
| Local syslog collector | SOC | `.10` |
| Wazuh/SIEM | Separate host / deferred | Address to be assigned when that host and route exist |
| Backup target | BACKUP | `.10` |
| Reverse proxy/load balancer | DMZ | `.10` |
| Web workload | WEB | `.10` |
| Application workload | APP | `.10` |
| Database workload | DATA | `.10` |

These are placeholders for planning only. Record actual assignments, MACs, hostnames, and DHCP reservations in an inventory when deployed.

## Cloud addressing

If cloud is included, select a non-overlapping VPC/VNet range after the lab block is confirmed. Route only the required application prefixes over the site-to-site tunnel. Do not advertise `10.60.0.0/16` wholesale unless every subnet is intended to be reachable.
