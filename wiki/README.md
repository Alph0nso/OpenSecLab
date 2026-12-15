# OpenSecLab Learning Wiki

This wiki is the self-study guide for understanding and building the lab. Read it alongside the architecture documents: the architecture describes the intended design, while this wiki explains a safe order for learning and implementation.

## Read this first

The enterprise design is **proposed**, not deployed. Treat every address, interface, VLAN, VM size, and traffic rule as a plan until it has been configured and checked. Use synthetic accounts and data. Keep passwords, private keys, VPN profiles, and unredacted configuration exports out of the repository.

The lab models enterprise roles on one Windows 11 PC with an i5-4460, 16 GB RAM, and VirtualBox 7.2.22. It is a staged learning environment, not a resilient production network. The [hardware plan](../architecture/README.md#hardware-fit-for-the-current-pc) explains why only a small branch should run at first and why full Wazuh is deferred to another host.

## Architecture reading map

- [Architecture overview and stages](../architecture/README.md) — scope, VirtualBox approach, resource limits, and intended build order.
- [Topology and switch hierarchy](../architecture/topology.md) — how OPNsense, core/distribution switches, access switches, and endpoints connect.
- [Network zones](../architecture/network-zones.md) — what each VLAN is for and which trust boundary it represents.
- [IP addressing plan](../architecture/ip-addressing.md) — candidate subnets, gateways, and service addresses.
- [Communication matrix](../architecture/communication-matrix.md) — intended allowed and denied paths.
- [Security architecture](../architecture/security-architecture.md) — management, identity, detection, logging, backup, and cloud boundaries.
- [Editable topology diagram](../architecture/topology.mmd) — Mermaid source for the proposed design.

## Lab journal

- [Lab 0: Host and address preflight](00-lab-preflight.md) — first read-only checks and what they mean.
- [Lab 1: First VLAN path plan](01-first-vlan-path.md) — adapter map for the small four-VM proof (not built yet).

## Learning and build path

Follow the stages in order. Each stage should produce a short note with the date, configuration change, expected result, observed result, and sanitized evidence. Mark a stage **implemented** only after configuration; mark it **validated** only after the relevant positive and negative checks pass.

### 0. Prepare and understand the design

**Learn:** routers make Layer 3 decisions; switches forward Layer 2 frames; VLANs separate Layer 2 broadcast domains; firewall rules decide which routed flows are allowed.

**Do:** read the architecture map above, check that the proposed `10.60.0.0/16` lab range does not overlap your home LAN or VPN routes, and note the PC's available RAM and disk space before each session.

**Check:** you can explain the path from an endpoint, through its access switch and core switch, to the OPNsense gateway. Do not configure the full topology yet.

### 1. Prove one small switching and firewall path

**Learn:** VirtualBox Internal Networks act as virtual Ethernet segments. A segment is one simulated cable; the two adapters at its ends attach to that same name. Open vSwitch must sit between separate segments to do the switching. A VLAN trunk carries tagged traffic; an access link connects an endpoint to one VLAN.

**Do:** start with four VMs: OPNsense, CORE-DIST, one access switch, and one lightweight Linux endpoint. Connect one endpoint VLAN through the two switches to OPNsense. Use separate two-ended Internal Network segments for each simulated cable. Follow [the switch hierarchy](../architecture/topology.md#virtualbox-switch-hierarchy); keep within the four adapters shown in VirtualBox Manager.

**Check:** verify link state and MAC learning at each switch, then verify the endpoint reaches only its intended gateway. Confirm a prohibited path is blocked. Test VLAN tag handling on this VirtualBox and adapter setup before expanding the tree. The design has not yet passed this proof.

### 2. Add zones and firewall policy gradually

**Learn:** a VLAN is not a complete security policy by itself. Inter-VLAN routing should pass through OPNsense, where explicit rules can allow required flows and deny others.

**Do:** add one zone at a time using the [zone list](../architecture/network-zones.md), [addressing plan](../architecture/ip-addressing.md), and [communication matrix](../architecture/communication-matrix.md). Add access-switch VMs when a branch runs out of adapters; do not create loops in the initial tree.

**Check:** test the gateway and intended service for each zone. Also test representative denied paths and inspect firewall logs. Record actual results instead of copying the proposed policy as evidence.

### 3. Add core services and identity

**Learn:** internal DNS, DHCP, time, and directory services are dependencies for many enterprise workflows. DHCP broadcasts do not cross VLAN boundaries unless a relay or local scope is configured.

**Do:** choose one directory platform, then add only the DNS, DHCP, time, and client services required for the current exercise. Keep the host count and memory budget visible.

**Check:** validate address assignment, name resolution, time synchronization, and a test login from an approved client. Confirm guest and untrusted zones cannot administer these services.

### 4. Build the application path

**Learn:** a DMZ front end, web tier, application tier, and database tier have distinct roles and should communicate only along documented service paths.

**Do:** build one small service path at a time. Use synthetic data and add only the required firewall rules for the selected applications.

**Check:** confirm the intended request works end to end, while direct internet-to-internal, user-to-database, and DMZ-to-database paths remain blocked.

### 5. Add administration and remote access

**Learn:** VPN encryption does not grant broad authorization. Ordinary remote users and administrators need different access policies.

**Do:** implement separate user and administrator access paths only after the core network works. The intended administrator path is VPN, privileged access workstation, jump host, then named target.

**Check:** verify each account can reach only its intended entry point and targets. Keep management interfaces off the public WAN.

### 6. Add monitoring and recovery

**Learn:** logs and IDS alerts are useful only when sources, transport, retention, and sensor visibility are understood. A passive sensor sees only the traffic mirrored to it.

**Do:** begin with local syslog collection and a documented Suricata observation point. Full Wazuh is deferred until a separate host can meet its resource needs alongside the lab.

**Check:** generate a harmless test event, verify the expected log or alert arrives, and record which links the sensor can and cannot observe. Later add restricted backups and perform a restore exercise.

## Document status

- **Proposed:** design intent only; not configured or tested.
- **Implemented:** configured in the lab; validation may still be incomplete.
- **Validated:** expected and denied behavior has been checked and evidence recorded.

Keep the project README and architecture status current as the lab advances. The material under [history](../history/original-project.md) describes the earlier lab and is not an instruction to rebuild that retired design.

# OpenSecLab Learning Wiki

This wiki is the self-study guide for understanding and building the lab. Read it alongside the architecture documents: the architecture describes the intended design, while this wiki explains a safe order for learning and implementation.

## Read this first

The enterprise design is **proposed**, not deployed. Treat every address, interface, VLAN, VM size, and traffic rule as a plan until it has been configured and checked. Use synthetic accounts and data. Keep passwords, private keys, VPN profiles, and unredacted configuration exports out of the repository.

The lab models enterprise roles on one Windows 11 PC with an i5-4460, 16 GB RAM, and VirtualBox 7.2.22. It is a staged learning environment, not a resilient production network. The [hardware plan](../architecture/README.md#hardware-fit-for-the-current-pc) explains why only a small branch should run at first and why full Wazuh is deferred to another host.

## Architecture reading map

- [Architecture overview and stages](../architecture/README.md) — scope, VirtualBox approach, resource limits, and intended build order.
- [Topology and switch hierarchy](../architecture/topology.md) — how OPNsense, core/distribution switches, access switches, and endpoints connect.
- [Network zones](../architecture/network-zones.md) — what each VLAN is for and which trust boundary it represents.
- [IP addressing plan](../architecture/ip-addressing.md) — candidate subnets, gateways, and service addresses.
- [Communication matrix](../architecture/communication-matrix.md) — intended allowed and denied paths.
- [Security architecture](../architecture/security-architecture.md) — management, identity, detection, logging, backup, and cloud boundaries.
- [Editable topology diagram](../architecture/topology.mmd) — Mermaid source for the proposed design.

## Lab journal

- [Lab 0: Host and address preflight](00-lab-preflight.md) — first read-only checks and what they mean.
- [Lab 1: First VLAN path plan](01-first-vlan-path.md) — adapter map for the small four-VM proof (not built yet).

## Project records

- [Configuration artifact rules](../configs/README.md) — what to save and how to sanitize it.
- [Script rules](../scripts/README.md) — purpose, safe use, and documentation expectations.
- [Validation and evidence process](../validation/README.md) — how we record checks and outcomes.

## Learning and build path

Follow the stages in order. Each stage should produce a short note with the date, configuration change, expected result, observed result, and sanitized evidence. Mark a stage **implemented** only after configuration; mark it **validated** only after the relevant positive and negative checks pass.

### 0. Prepare and understand the design

**Learn:** routers make Layer 3 decisions; switches forward Layer 2 frames; VLANs separate Layer 2 broadcast domains; firewall rules decide which routed flows are allowed.

**Do:** read the architecture map above, check that the proposed `10.60.0.0/16` lab range does not overlap your home LAN or VPN routes, and note the PC's available RAM and disk space before each session.

**Check:** you can explain the path from an endpoint, through its access switch and core switch, to the OPNsense gateway. Do not configure the full topology yet.

### 1. Prove one small switching and firewall path

**Learn:** VirtualBox Internal Networks act as virtual Ethernet segments. A segment is one simulated cable; the two adapters at its ends attach to that same name. Open vSwitch must sit between separate segments to do the switching. A VLAN trunk carries tagged traffic; an access link connects an endpoint to one VLAN.

**Do:** start with four VMs: OPNsense, CORE-DIST, one access switch, and one lightweight Linux endpoint. Connect one endpoint VLAN through the two switches to OPNsense. Use separate two-ended Internal Network segments for each simulated cable. Follow [the switch hierarchy](../architecture/topology.md#virtualbox-switch-hierarchy); keep within the four adapters shown in VirtualBox Manager.

**Check:** verify link state and MAC learning at each switch, then verify the endpoint reaches only its intended gateway. Confirm a prohibited path is blocked. Test VLAN tag handling on this VirtualBox and adapter setup before expanding the tree. The design has not yet passed this proof.

### 2. Add zones and firewall policy gradually

**Learn:** a VLAN is not a complete security policy by itself. Inter-VLAN routing should pass through OPNsense, where explicit rules can allow required flows and deny others.

**Do:** add one zone at a time using the [zone list](../architecture/network-zones.md), [addressing plan](../architecture/ip-addressing.md), and [communication matrix](../architecture/communication-matrix.md). Add access-switch VMs when a branch runs out of adapters; do not create loops in the initial tree.

**Check:** test the gateway and intended service for each zone. Also test representative denied paths and inspect firewall logs. Record actual results instead of copying the proposed policy as evidence.

### 3. Add core services and identity

**Learn:** internal DNS, DHCP, time, and directory services are dependencies for many enterprise workflows. DHCP broadcasts do not cross VLAN boundaries unless a relay or local scope is configured.

**Do:** choose one directory platform, then add only the DNS, DHCP, time, and client services required for the current exercise. Keep the host count and memory budget visible.

**Check:** validate address assignment, name resolution, time synchronization, and a test login from an approved client. Confirm guest and untrusted zones cannot administer these services.

### 4. Build the application path

**Learn:** a DMZ front end, web tier, application tier, and database tier have distinct roles and should communicate only along documented service paths.

**Do:** build one small service path at a time. Use synthetic data and add only the required firewall rules for the selected applications.

**Check:** confirm the intended request works end to end, while direct internet-to-internal, user-to-database, and DMZ-to-database paths remain blocked.

### 5. Add administration and remote access

**Learn:** VPN encryption does not grant broad authorization. Ordinary remote users and administrators need different access policies.

**Do:** implement separate user and administrator access paths only after the core network works. The intended administrator path is VPN, privileged access workstation, jump host, then named target.

**Check:** verify each account can reach only its intended entry point and targets. Keep management interfaces off the public WAN.

### 6. Add monitoring and recovery

**Learn:** logs and IDS alerts are useful only when sources, transport, retention, and sensor visibility are understood. A passive sensor sees only the traffic mirrored to it.

**Do:** begin with local syslog collection and a documented Suricata observation point. Full Wazuh is deferred until a separate host can meet its resource needs alongside the lab.

**Check:** generate a harmless test event, verify the expected log or alert arrives, and record which links the sensor can and cannot observe. Later add restricted backups and perform a restore exercise.

## Document status

- **Proposed:** design intent only; not configured or tested.
- **Implemented:** configured in the lab; validation may still be incomplete.
- **Validated:** expected and denied behavior has been checked and evidence recorded.

Keep the project README and architecture status current as the lab advances. The material under [history](../history/original-project.md) describes the earlier lab and is not an instruction to rebuild that retired design.
