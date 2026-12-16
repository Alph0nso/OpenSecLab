# OpenSecLab — Project Evolution

> **Historical note:** The Generation 2 six-zone OPNsense/VLAN design below was a proposal and was not deployed. It has been superseded as the rebuild baseline by the clean-slate design in [architecture overview](../architecture/README.md). Keep this file as a record of project evolution; use `architecture/` for the current design.

## 1. Introduction

OpenSecLab began as a practical networking laboratory built to understand how networks operate, how systems communicate, and how network security controls are implemented.

The original objective was to build a small environment using virtual machines, Linux routing, and firewall rules.

As the project developed, its scope expanded beyond basic networking.

The project evolved into an enterprise-style network engineering and cybersecurity laboratory designed to demonstrate network architecture, infrastructure services, segmentation, security monitoring, and defensive security operations.

This document preserves that evolution.

---

## 2. Generation 1 — Foundational Network Lab

### Objective

Build a functional routed network using Ubuntu Server and VirtualBox.

### Architecture

The original environment used an Ubuntu Server virtual machine as a central router.

It connected two isolated internal networks and a VirtualBox NAT network.

### Components

| Component | Purpose |
|---|---|
| Ubuntu Server 26.04.1 LTS | Central router |
| Ubuntu-Client | LAN endpoint |
| Second Ubuntu client | Development endpoint |
| VirtualBox NAT | Outbound connectivity |
| VirtualBox Internal Networks | Network isolation |

### Implemented Network Design

| Network | Subnet | Gateway |
|---|---|---|
| LAB-LAN | `192.168.10.0/24` | `192.168.10.1` |
| LAB-DEV | `192.168.20.0/24` | `192.168.20.1` |
| VirtualBox NAT | `10.0.2.0/24` | `10.0.2.2` |

The Ubuntu router had three network interfaces:

- NAT interface for outbound connectivity.
- LAN interface for the first internal network.
- DEV interface for the second internal network.

### Implemented Capabilities

- IPv4 routing.
- IP forwarding.
- Network address translation.
- Stateful packet filtering.
- LAN and DEV network separation.
- Persistent firewall configuration.
- SSH access to the router.
- Basic network troubleshooting.

The firewall used a default-drop forwarding policy, allowing required outbound traffic while blocking direct LAN-to-DEV communication.

### Learning Outcomes

Generation 1 established practical understanding of:

- IP addressing and subnetting.
- Default gateways.
- Routing tables.
- Packet forwarding.
- NAT.
- Firewall chains and rules.
- ARP.
- DNS and DHCP investigation.
- Network troubleshooting.

It provided the technical foundation for the larger project.

---

## 3. Why the Architecture Evolved

The original environment demonstrated important networking concepts, but it did not represent a complete enterprise network.

It lacked several capabilities that would be expected in a larger infrastructure:

- Dedicated enterprise firewall platform.
- VLAN-based network segmentation.
- Dedicated DMZ.
- Dedicated management network.
- Centralized server infrastructure.
- Centralized security monitoring.
- Network intrusion detection.
- Defined administrative access paths.
- Formalized security policies.

The next generation was therefore designed around a more realistic enterprise architecture.

The objective was not to discard the original work.

It was to build on the knowledge gained from it.

---

## 4. Generation 2 — Enterprise Architecture

### Objective

Develop a segmented enterprise-style virtual network with centralized security controls and monitoring.

### Architectural Changes

| Area | Generation 1 | Generation 2 |
|---|---|---|
| Routing | Ubuntu Linux router | OPNsense |
| Network segmentation | Two internal networks | Six VLAN-based zones |
| Firewall | Linux iptables | OPNsense |
| Switching | VirtualBox internal networks | Planned VLAN-aware Layer 2 switch |
| DMZ | Not present | Dedicated DMZ |
| Management | Basic SSH access | Dedicated management zone |
| Security monitoring | Manual investigation | Wazuh SOC |
| Network detection | Not implemented | Suricata |
| Infrastructure | Basic Linux clients | Dedicated server roles |

### Planned Network Zones

| VLAN | Zone | Purpose |
|---|---|---|
| 10 | LAN | Employee endpoints |
| 20 | DEV | Development systems |
| 30 | DMZ | External-facing services |
| 40 | MGMT | Privileged administration |
| 50 | SERVER | Internal infrastructure |
| 60 | SOC | Security monitoring |

### Planned Security Stack

- OPNsense for routing and firewall enforcement.
- Suricata for network intrusion detection and potential prevention.
- Wazuh for endpoint monitoring and centralized security analysis.
- Linux and Windows systems for infrastructure and endpoint testing.

These components will be implemented and validated in later project phases.

---

## 5. Development Philosophy

OpenSecLab follows several engineering principles.

### Understand Before Implementing

Every major component should have a documented purpose.

### Design Before Deployment

Architecture, addressing, security zones, and communication requirements should be defined before implementation.

### Validate Every Important Change

A service being installed does not prove that it works correctly.

Connectivity, access control, logging, and monitoring must be tested.

### Document Decisions

Important design decisions, limitations, troubleshooting steps, and lessons learned should be recorded.

### Preserve Project History

Earlier implementations should remain available as evidence of development and learning.

---

## 6. Repository and History

The project uses one GitHub repository to preserve its development history.

The original networking implementation and documentation remain part of the repository's history.

The new architecture introduces a more structured organization for future development.

This allows visitors to understand both:

1. What was originally implemented.
2. How and why the architecture evolved.

The original topology is preserved separately from the new authoritative architecture diagram.

---

## 7. Status at the Time of the Generation 2 Proposal

This table records project status when the Generation 2 proposal was written. It is historical and does not describe the current clean-slate enterprise design.

| Area | Status |
|---|---|
| Original Ubuntu routing lab | Implemented |
| Original network documentation | Created |
| Enterprise architecture design | In progress |
| IP addressing plan | Documented |
| Network zones | Documented |
| Security architecture | Documented |
| Communication matrix | Documented |
| New enterprise topology | Drafted |
| Linux VLAN switch | Not implemented |
| OPNsense | Not implemented |
| Wazuh | Not implemented |
| Suricata | Not implemented |

Use the current status in the root README and `architecture/` documents for the rebuild.

---

## 8. Project Vision

The long-term goal is to develop OpenSecLab into a documented, reproducible enterprise-style network and defensive security environment.

The finished project should demonstrate more than the ability to install security tools.

It should demonstrate the ability to:

- Design a segmented network.
- Implement routing and firewall policies.
- Deploy infrastructure services.
- Secure administrative access.
- Monitor endpoints and network activity.
- Investigate security events.
- Validate security controls.
- Document engineering decisions.
- Explain how the complete architecture works.

OpenSecLab is intended to be an evolving engineering project, with each generation building on the experience and lessons of the previous one.
