# Enterprise Network Topology

**Status: proposed VirtualBox target.** See [topology.mmd](topology.mmd) for the editable diagram. Final subnets and the VLAN/trunk behavior still require validation.

## VirtualBox switch hierarchy

Use Linux/Open vSwitch VMs to represent core/distribution and access switches. The OPNsense VM needs only a WAN adapter and a tagged trunk adapter for the planned design. A core/distribution switch VM uses one adapter for its parent trunk and up to three adapters for downstream trunks. Access-switch VMs use one trunk and up to three endpoint links. Add another switch VM to grow the topology instead of adding all VLANs directly to OPNsense. VirtualBox Manager exposes four adapters; the official manual documents up to eight through `VBoxManage`, but this design uses the GUI limit. See [VirtualBox 7.2 networking documentation](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

Each simulated cable uses its own named VirtualBox Internal Network with exactly two attached adapters: the two ends of one trunk or access link. The Open vSwitch VM must sit between the link segments and perform the forwarding/tagging. If endpoints share an Internal Network with each other, VirtualBox bridges them directly and bypasses OVS. Set switch VM adapters to Promiscuous Mode **Allow All** so the switch can receive frames addressed to downstream MACs. Validate tag handling on the installed VirtualBox and adapter versions before connecting all zones.

### Proposed switch inventory

| VM | Adapter 1 | Adapter 2 | Adapter 3 | Adapter 4 |
|---|---|---|---|---|
| OPNsense | WAN: VirtualBox NAT | Tagged trunk to CORE-DIST | Spare | Spare |
| CORE-DIST | Trunk to OPNsense | Trunk to ACCESS-USER | Trunk to ACCESS-SERVER | Trunk to DIST-SECURITY |
| DIST-SECURITY | Trunk to CORE-DIST | Trunk to ACCESS-SECURITY | Trunk to ACCESS-SHARED | SPAN link to MON-SENSOR |
| ACCESS-USER | Trunk to CORE-DIST | Access VLAN 10 USERS | Access VLAN 20 DEV | Access VLAN 110 CORP-WIFI |
| ACCESS-SERVER | Trunk to CORE-DIST | Access VLAN 30 DMZ | Access VLAN 40 WEB | Access VLAN 41 APP |
| ACCESS-SECURITY | Trunk to DIST-SECURITY | Access VLAN 50 DATA | Access VLAN 60 MGMT | Access VLAN 70 SOC |
| ACCESS-SHARED | Trunk to DIST-SECURITY | Access VLAN 80 GUEST | Access VLAN 90 BACKUP | Access VLAN 100 CORE |

Each switch uses one parent trunk and up to three downstream ports. The first version is a loop-free tree; add redundant trunk links only after configuring and validating spanning tree. Each additional endpoint consumes an access port; add another access-switch VM when a switch runs out of adapters.

The optional sensor adapter receives a mirror of the DIST-SECURITY trunk/ports only. It will not see traffic on other switch branches unless those switches also mirror traffic to a sensor. Suricata on OPNsense can inspect its selected firewall interfaces separately; validate that coverage independently.

## Layers and components

### Access and remote users

- Corporate wired endpoints and corporate wireless clients join the user zone after authentication.
- Guest wireless uses an isolated guest zone with internet-only access.
- Remote users terminate on the perimeter VPN. User VPN policy grants approved application access only. Administrator VPN policy is separate and leads to a privileged access workstation (PAW), then the jump host.

### Perimeter and DMZ

- ISP/WAN connects to the OPNsense perimeter firewall.
- The firewall terminates remote-access VPN and routes all inter-zone traffic.
- Internet-published services terminate on a reverse proxy/load balancer, optionally protected by a WAF, in the DMZ.
- Inbound rules expose only required service ports to the DMZ. No internet-originated route reaches application, data, management, or SOC zones.
- Suricata may run inline at a supported firewall interface or as a passive sensor. Passive placement requires a documented TAP/SPAN feed.

### Internal application and service network

- Web tier accepts requests only from the DMZ load balancer/reverse proxy.
- Application tier accepts requests only from the web tier or other named callers.
- Data tier accepts database sessions only from approved application hosts.
- Infrastructure services host directory controllers, DNS, DHCP, and time services. Workloads use the directory for centralized identity where appropriate.
- Build/development hosts are separate from user endpoints and production-like service tiers.

### Management, monitoring, and recovery

- PAWs and a jump host provide the privileged path to network and server management interfaces.
- The local SOC VLAN starts with a lightweight syslog collector. Wazuh all-in-one is deferred to a separate host because the current PC cannot meet its recommended resources alongside the active network path.
- A passive network sensor receives selected traffic from documented observation points; avoid assuming that a single SPAN port can observe every full-duplex link at line rate.
- Backup services are isolated. Production systems may initiate only documented backup flows; ordinary user, DMZ, and guest systems cannot administer the backup environment.

### Cloud and external services

- A cloud VPC is a separate routed trust boundary reached through a site-to-site VPN only when required.
- SaaS and third-party APIs are reached through constrained application egress, an API gateway/proxy where useful, and documented credentials/secrets management.
- Cloud identity, flow, and audit events can be forwarded to central monitoring when the SIEM host is available. No cloud route is trusted merely because a VPN exists.

## Resilience statement

The first implementation is expected to run on one host with one firewall and a staged set of switch VMs. That is a functional learning lab, not a highly available enterprise deployment. Record those single points of failure. Firewall HA, switch redundancy, dual internet paths, and SIEM recovery are stretch goals that require additional resources and explicit tests.

## Implementation detail to record

Before changing the diagram to implemented, document the hypervisor virtual switch/trunk behavior, VLAN tags, OPNsense interface-to-VLAN mapping, gateways, DHCP scopes, VPN address pools, cloud routes, and the actual service locations. Keep secrets and real credentials out of the repository.
