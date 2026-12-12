# OpenSecLab IP Addressing Plan

## 1. Purpose

This document defines the IPv4 addressing scheme for the OpenSecLab enterprise network.

It establishes the network ranges, VLAN gateways, infrastructure addresses, endpoint allocation ranges, and addressing conventions used throughout the environment.

The objective is to maintain a predictable and scalable addressing structure.

> **Status:** Proposed design. Addresses must be validated against the final topology before implementation.

---

## 2. Addressing Overview

OpenSecLab uses the private IPv4 address space:

`192.168.0.0/16`

The enterprise environment is divided into six `/24` networks.

Each network corresponds to a dedicated VLAN and security zone.

| VLAN | Zone | Network | Subnet Mask | Gateway |
|---|---|---|---|---|
| 10 | LAN | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` |
| 20 | DEV | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` |
| 30 | DMZ | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` |
| 40 | MGMT | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` |
| 50 | SERVER | `192.168.50.0/24` | `255.255.255.0` | `192.168.50.1` |
| 60 | SOC | `192.168.60.0/24` | `255.255.255.0` | `192.168.60.1` |

Each `/24` network provides 254 usable IPv4 addresses.

---

## 3. Address Allocation Convention

The following convention will be used across the network zones.

| Address Range | Intended Use |
|---|---|
| `.1` | Default gateway |
| `.2 – .19` | Network infrastructure |
| `.20 – .49` | Servers and core services |
| `.50 – .99` | Reserved infrastructure and future services |
| `.100 – .199` | DHCP client allocation |
| `.200 – .239` | Static endpoint allocation |
| `.240 – .254` | Reserved for future use |

This is a planning convention, not an automatic DHCP configuration.

Specific address assignments will be recorded in the relevant network inventory.

---

## 4. Proposed Infrastructure Address Allocation

### VLAN 10 — LAN

Network: `192.168.10.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.10.1` | OPNsense | Default gateway |
| `192.168.10.10` | Ubuntu-Client | Employee workstation |

### VLAN 20 — DEV

Network: `192.168.20.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.20.1` | OPNsense | Default gateway |
| `192.168.20.10` | Ubuntu-Dev | Developer workstation |

### VLAN 30 — DMZ

Network: `192.168.30.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.30.1` | OPNsense | Default gateway |
| `192.168.30.10` | Ubuntu-Web | Web server |
| `192.168.30.20` | Ubuntu-Proxy | Reverse proxy |

### VLAN 40 — MGMT

Network: `192.168.40.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.40.1` | OPNsense | Default gateway |
| `192.168.40.10` | Admin-Workstation | Administrative workstation |
| `192.168.40.20` | Ubuntu-Jump | Administrative jump host |

### VLAN 50 — SERVER

Network: `192.168.50.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.50.1` | OPNsense | Default gateway |
| `192.168.50.10` | Ubuntu-Core | DNS, DHCP and NTP |
| `192.168.50.20` | Ubuntu-App | Application backend |
| `192.168.50.30` | Ubuntu-DB | Database server |

### VLAN 60 — SOC

Network: `192.168.60.0/24`

| Address | Device | Purpose |
|---|---|---|
| `192.168.60.1` | OPNsense | Default gateway |
| `192.168.60.10` | Wazuh-All-in-One | Security monitoring platform |

All device assignments above are proposed. They are not evidence of deployed systems.

---

## 5. DHCP Address Allocation

DHCP will be used for appropriate endpoint networks.

Proposed dynamic allocation range:

`192.168.X.100 – 192.168.X.199`

The value of `X` depends on the VLAN.

For example:

| VLAN | DHCP Range |
|---|---|
| LAN | `192.168.10.100 – 192.168.10.199` |
| DEV | `192.168.20.100 – 192.168.20.199` |

Infrastructure servers, gateways, and network devices will use reserved or static addresses.

DHCP scopes will only be enabled on networks that require dynamic addressing.

Because DHCP broadcasts do not cross Layer 3 boundaries automatically, DHCP distribution across VLANs must be implemented using an appropriate DHCP service or relay arrangement.

---

## 6. DNS Configuration

The intended internal DNS server is:

`192.168.50.10`

Internal clients should use the internal DNS service for organizational hostnames.

The DNS server will forward external queries to approved upstream resolvers.

DNS access will be controlled through firewall policies.

The internal DNS service will eventually provide name resolution for infrastructure components and services.

---

## 7. Default Gateway Architecture

All enterprise VLANs will use OPNsense as their default gateway.

| VLAN | Gateway Interface |
|---|---|
| 10 | OPNsense VLAN 10 |
| 20 | OPNsense VLAN 20 |
| 30 | OPNsense VLAN 30 |
| 40 | OPNsense VLAN 40 |
| 50 | OPNsense VLAN 50 |
| 60 | OPNsense VLAN 60 |

OPNsense will perform inter-VLAN routing and enforce the corresponding firewall policies.

The Linux switching layer will operate at Layer 2 and will not perform inter-VLAN routing.

---

## 8. Virtualization Network Considerations

VirtualBox will provide the underlying virtual network connectivity.

The proposed internal network names are:

| VirtualBox Network | Purpose |
|---|---|
| `OSL-WAN` | External connectivity for the firewall |
| `OSL-TRUNK` | Tagged VLAN connection |
| `OSL-VLAN10` | LAN access network |
| `OSL-VLAN20` | DEV access network |
| `OSL-VLAN30` | DMZ access network |
| `OSL-VLAN40` | MGMT access network |
| `OSL-VLAN50` | SERVER access network |
| `OSL-VLAN60` | SOC access network |

The VLAN-aware Linux switch will connect the access networks to the tagged trunk.

This switching design must be validated experimentally before production-style configuration is finalized.

---

## 9. Addressing and Security Considerations

- Gateways must not overlap with endpoint allocations.
- Infrastructure addresses must be documented.
- Static assignments must not fall within active DHCP pools unless properly reserved.
- Each endpoint must use the gateway assigned to its VLAN.
- Internal DNS should be used for organizational name resolution.
- Network devices and infrastructure services should have predictable addresses.
- Unused address space should remain available for future expansion.

---

## 10. Future Expansion

The addressing plan reserves room for future services.

Potential additions include:

- Additional application servers.
- Dedicated backup infrastructure.
- Certificate authority services.
- Network monitoring systems.
- Additional endpoint networks.
- Separate database environments.
- Additional security monitoring components.

New network zones should only be introduced when there is a clear security or operational requirement.

---

## 11. Related Documentation

- [Architecture Overview](README.md)
- [Network Topology](topology.mmd)
- [Network Zones](network-zones.md)
- [Security Architecture](security-architecture.md)
- [Communication Matrix](communication-matrix.md)