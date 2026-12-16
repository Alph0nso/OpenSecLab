# OpenSecLab Enterprise Architecture

## Purpose and status

This is the proposed target for OpenSecLab, an amateur learning project about networking and cybersecurity that I am doing before university. It lays out an enterprise-style network to build and study in VirtualBox, in stages that fit the available PC. It is a learning design, not a production architecture or evidence that the systems have been deployed.

**Status: proposed.** This design does not claim that the networks, VMs, firewall rules, identity services, or monitoring stack exist. The previous LAB-LAN/LAB-DEV subnets and their VMs, along with the former six-zone draft, are excluded from this target. The enterprise design defines a new DEV zone with a new address plan. Earlier records remain in `history/` for provenance only.

## Target scope

The logical design includes:

1. WAN edge and stateful perimeter firewall.
2. Separate public-service DMZ and internal user, development, infrastructure, application, and data zones.
3. Corporate wireless and isolated guest access.
4. Remote-access VPN with separate user and administrator access policy.
5. Load balancer/reverse proxy and optional WAF ahead of web services.
6. Separate web, application, and database tiers.
7. Directory, DNS, DHCP, and time services.
8. Privileged access workstation and jump host for administration.
9. SOC zone with local syslog collection, endpoint telemetry, firewall logs, and IDS alerts; full Wazuh SIEM runs on a separate host if available.
10. Restricted backup network and controlled backup paths.
11. Optional site-to-site cloud link and outbound third-party API integrations.

## Logical traffic model

- The perimeter firewall is the default gateway and policy point for every VLAN. Layer 2 switching carries VLANs only; it does not route around the firewall.
- Internet users reach only published DMZ services through explicit inbound firewall and load-balancer policies.
- DMZ workloads can reach only named application endpoints and required infrastructure services. They cannot directly reach the database or management plane.
- Users reach approved application entry points; only the application tier can initiate the required database connections.
- Admins enter through a dedicated VPN policy and privileged workstation/jump path. User VPN clients do not receive administrator reachability.
- Security telemetry flows to the SOC. Passive IDS sensors receive traffic only from planned TAP/SPAN visibility points; a sensor does not automatically see every VLAN.
- Cloud and third-party systems are external trust boundaries. Use a site-to-site VPN for private routed workloads where justified; use narrowly scoped application/API egress for SaaS integrations. Do not bridge a cloud VPC into all internal networks by default.

## VirtualBox switching decision

Model core/distribution and access switching with Linux/Open vSwitch VMs. Keep each switch VM to the four adapters exposed in VirtualBox Manager: one parent/uplink trunk and up to three child trunks or access links. OPNsense uses a WAN adapter and one VLAN trunk to the core switch instead of one adapter per zone. A small switch tree scales the topology without exceeding the per-VM GUI limit.

VirtualBox also documents up to eight adapters per VM when the additional adapters are configured with `VBoxManage`; the project does not depend on that CLI-only option. Named Internal Networks act as virtual Ethernet switches, so give each simulated cable a unique name and connect only its two endpoint adapters. This keeps Open vSwitch in the data path. Enable promiscuous mode on switch VM adapters and validate VLAN tag handling with the selected adapter model. See [VirtualBox 7.2 networking documentation](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

The rationale is to practice actual switch roles and VLAN trunk/access behavior while keeping the old LAB-LAN/LAB-DEV VMs and the unimplemented six-zone proposal out of the new design. The switch hierarchy, adapters, and segment names are specified in [topology.md](topology.md).

## Build stages

1. **Requirements and capacity:** record the installed VirtualBox version, estimate CPU/RAM/storage, identify license constraints, and check that the proposed private address block does not overlap with host, VPN, or cloud routes.
2. **Network foundation:** implement the VirtualBox Open vSwitch hierarchy, VLAN trunks, OPNsense interfaces, WAN egress, and baseline deny policy. Prove each zone is isolated as intended.
3. **Core services and identity:** add directory, internal DNS, DHCP, time sync, and a small client population. Test authentication and name resolution.
4. **Application path:** build edge DMZ, load balancer/reverse proxy, web tier, app tier, and database tier in order. Add only required flows.
5. **Administration and remote access:** build the privileged workstation/jump path and separate user/admin VPN policies with MFA where the selected stack supports it.
6. **Security monitoring:** add local syslog forwarding and validate Suricata visibility and alerts at documented observation points. Add Wazuh agents only when a separate SIEM host is available.
7. **Backup, cloud, and integrations:** add restricted backup traffic and optional IPsec/cloud/API links. Test recovery and access boundaries.
8. **Resilience and capstone:** document single points of failure; add HA only if hardware and project scope support it; complete end-to-end validation and evidence.

Each stage must have a diagram update, implementation record, permitted and denied traffic checks, and sanitized evidence before it is marked complete.

## Hardware fit for the current PC

Host check: Intel Core i5-4460 (4 cores / 4 logical processors), 16 GB RAM, Windows 11 Pro, VirtualBox 7.2.22, about 7.5 GB available RAM at the time of inspection, and about 229.5 GB free on D:. The Gigabyte H81M-D2V motherboard supports a maximum of 16 GB RAM, so there is no RAM upgrade headroom on this board. [Gigabyte specifications](https://www.gigabyte.com/Motherboard/GA-H81M-D2V-rev-20/sp)

The logical enterprise network can be built on this PC, but the entire server and SOC stack should not be expected to run together smoothly. Use staged run profiles and shut down VMs that are not part of the current exercise. Keep at least 3 GB free for Windows; with the currently observed 7.5 GB free, keep the initial active VM total at or below about 4.5 GB and add load only while Task Manager shows safe headroom.

| Component | Starting allocation | Operating guidance |
|---|---:|---|
| OPNsense | 3 GB RAM, 2 vCPU, 16 GB dynamic disk | 3 GB is the documented minimum; 4 GB is the reasonable OPNsense specification. Start at 3 GB for this learning lab and avoid adding heavy IDS/IPS features until measured. [OPNsense sizing](https://docs.opnsense.org/manual/hardware.html), [virtual install guidance](https://docs.opnsense.org/manual/virtuals.html) |
| Each headless Open vSwitch VM (Ubuntu Server 26.04.1 LTS candidate) | 1.5 GB RAM during ISO installation, 1 vCPU, up to 8 GB dynamic disk | Ubuntu lists 1.5 GB as the minimum system memory for an ISO install. Install Linux VMs one at a time. After installation, test a lower runtime allocation (start at 512 MB, then try 256 MB only if stable); these lower values are lab experiments, not Ubuntu installation requirements. The full proposed tree has six switch VMs; power on only the active branch. [Ubuntu Server requirements](https://ubuntu.com/download/server) |
| Minimal Linux endpoint/server | 1–2 GB RAM, 1 vCPU | Use server/minimal installs without a desktop. Run only the client and service VMs needed for the current flow. |
| Windows Server Core | 2 GB minimum starting point, 1 vCPU | Microsoft's minimum is 2 GB; Desktop Experience recommends 4 GB. Prefer Core for the directory-service exercise on this host. [Microsoft requirements](https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements) |
| Wazuh all-in-one | 8 GiB RAM, 4 vCPU, 50 GB storage recommended for 1–25 agents | This consumes the host's full logical CPU count and half its RAM before OPNsense or switches. Do not run it with the network/app stack on this PC; use a separate Wazuh host or defer the full SIEM stage. [Wazuh quickstart sizing](https://documentation.wazuh.com/current/quickstart.html) |

### Run profiles

1. **Switching and firewall:** install each Ubuntu switch VM separately with 1.5 GB assigned during installation, then test and reduce its runtime allocation before running multiple branches. The 4.5 GB starter runtime estimate assumes both switches remain stable at 256 MB each, plus OPNsense at 3 GB and one 1 GB endpoint. If the switches need 512 MB each, that profile is 5 GB; recheck Task Manager and leave safe memory for Windows before starting all four VMs together. Add branches one at a time.
2. **Core identity and applications:** keep the firewall and required switch path running; add one directory/services VM and only the current web/app/database exercise VMs. Shut down unused endpoints and branches.
3. **SOC demonstration:** use basic syslog forwarding for the local network exercise. The published Wazuh quickstart profile does not fit alongside the active lab on this 16 GB host; use a separate Wazuh host or defer the full SIEM stage rather than overcommitting the PC.

Store VM disks on D: and use dynamically allocated disks, but keep at least 50 GB free for Windows and snapshots. D: has enough space for a staged lab; simultaneous operation is primarily limited by RAM and CPU, not the current free disk space.

## Remaining design constraints

- Whether VLAN tags pass through the selected VirtualBox adapter model and Open vSwitch configuration; this needs a small proof before building the full tree.
- Actual guest counts and which stages need to run at the same time.
- Whether Windows Server/Active Directory is feasible, or a Linux identity option is preferred. Use one authoritative directory design, not AD and FreeIPA together by default.
- Whether cloud means a simulated environment or an actual AWS/Azure account and VPN tunnel.
- Whether the lab needs redundancy. A single OPNsense VM, switch, SIEM, and host are all single points of failure and must be represented honestly.
- Final IP ranges after checking for overlap with the user's LAN, VPNs, and any cloud networks.

## Related documents

- [Topology](topology.md)
- [Zones](network-zones.md)
- [Addressing](ip-addressing.md)
- [Communication policy](communication-matrix.md)
- [Security architecture](security-architecture.md)
