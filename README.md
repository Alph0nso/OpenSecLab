# OpenSecLab
### Enterprise Network Engineering & Cybersecurity Laboratory

OpenSecLab is a self-built enterprise network and cybersecurity laboratory designed to simulate the infrastructure, networking, and security operations of a modern organization.

The project focuses on designing, implementing, securing, monitoring, and maintaining an interconnected enterprise environment using open-source technologies and locally hosted virtual machines.

It combines practical network engineering with cybersecurity operations, providing a platform for experimenting with enterprise architecture, network segmentation, perimeter security, infrastructure services, centralized monitoring, and security investigation.

**This is an evolving engineering project. Its architecture is designed, implemented, tested, and documented incrementally.**

---

## Project Objectives

The primary objectives are to:

- Design a realistic enterprise network architecture.
- Implement VLAN-based network segmentation.
- Deploy and configure an enterprise perimeter firewall.
- Build isolated DMZ and internal server environments.
- Establish centralized network infrastructure services.
- Implement controlled administrative access.
- Deploy centralized security monitoring.
- Integrate network intrusion detection and prevention.
- Develop infrastructure automation and backup procedures.
- Perform security validation and documented investigations.

The project emphasizes understanding how enterprise systems interact rather than simply installing individual technologies.

---

## Architecture Overview

The target environment is designed around a centralized firewall, VLAN-aware switching, and dedicated network security zones.

### Network Zones

| VLAN | Zone | Subnet | Purpose |
|---|---|---|---|
| 10 | LAN | `192.168.10.0/24` | Employee endpoints |
| 20 | DEV | `192.168.20.0/24` | Development systems |
| 30 | DMZ | `192.168.30.0/24` | Externally facing services |
| 40 | MGMT | `192.168.40.0/24` | Infrastructure administration |
| 50 | SERVER | `192.168.50.0/24` | Internal infrastructure |
| 60 | SOC | `192.168.60.0/24` | Security monitoring |

All VLAN gateways are intended to reside on OPNsense.

### Core Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Perimeter Firewall | OPNsense | Routing, firewall policies and NAT |
| Layer 2 Switching | Linux Bridge | VLAN-aware switching |
| Network IDS/IPS | Suricata | Network traffic inspection |
| SIEM | Wazuh | Centralized security monitoring |
| Infrastructure Servers | Ubuntu Server | Internal network services |
| Identity Management | Active Directory / FreeIPA | Centralized identity |
| Automation | Ansible | Infrastructure configuration |
| Virtualization | VirtualBox | Virtual laboratory environment |

These are target components. Their implementation status is tracked through the project roadmap.

### Architecture Documentation

The architecture directory contains the current design specifications:

- [Architecture Overview](architecture/README.md)
- [Network Topology](architecture/topology.md)
- [IP Addressing Plan](architecture/ip-addressing.md)
- [Network Zones](architecture/network-zones.md)
- [Security Architecture](architecture/security-architecture.md)
- [Communication Matrix](architecture/communication-matrix.md)
- [Topology Diagram Source](architecture/topology.mmd)

---

## Security Design Principles

OpenSecLab follows these architectural principles:

**Network Segmentation**

Separate organizational systems according to their responsibilities and security requirements.

**Least Privilege**

Permit only the communication required for legitimate business functions.

**Default Deny**

Inter-zone communication is denied unless explicitly authorized.

**Defense in Depth**

Use multiple complementary security controls across network and endpoint layers.

**Centralized Monitoring**

Collect relevant security events for investigation and analysis.

**Controlled Administration**

Separate administrative access from ordinary user traffic.

**Verification**

Validate security controls through repeatable tests and supporting evidence.

---

## Project Roadmap

| Phase | Project Area | Status |
|---|---|---|
| 00 | Project Foundation | In Progress |
| 01 | Enterprise Architecture Design | Planned |
| 02 | Virtual Network Infrastructure | Planned |
| 03 | OPNsense Perimeter Security | Planned |
| 04 | Internal Infrastructure Services | Planned |
| 05 | Enterprise Server Infrastructure | Planned |
| 06 | Management and Identity Infrastructure | Planned |
| 07 | Security Operations Center | Planned |
| 08 | Network IDS/IPS Integration | Planned |
| 09 | Automation and Resilience | Planned |
| 10 | Security Validation and Investigations | Planned |
| 11 | Advanced Enterprise Extensions | Planned |
| 12 | Final Capstone and Portfolio | Planned |

The roadmap represents the intended development direction, not a claim that these systems have already been deployed.

---

## Repository Structure

```text
OpenSecLab/
│
├── README.md
│
├── architecture/
│   ├── README.md
│   ├── topology.md
│   ├── topology.mmd
│   ├── ip-addressing.md
│   ├── network-zones.md
│   ├── security-architecture.md
│   └── communication-matrix.md
│
├── implementation/
│
├── validation/
│
├── configs/
│
├── scripts/
│
├── screenshots/
│
└── history/
    ├── original-project.md
    └── generation-1/
        ├── diagrams/
        ├── documentation/
        └── labs/
```

### Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `architecture/` | Network topology, addressing and architectural design |
| `implementation/` | Deployment procedures and implementation documentation |
| `validation/` | Repeatable tests and verification results |
| `configs/` | Relevant infrastructure configuration files |
| `scripts/` | Automation and utility scripts |
| `screenshots/` | Visual implementation evidence |
| `history/` | Previous architecture, documentation and project evolution |

The repository separates architectural design, practical implementation, validation, and historical material.

---

## Implementation and Evidence

Every major implementation should be documented.

Technical documentation should explain:

1. What the component does.
2. Why it is required.
3. How it integrates into the architecture.
4. How it is configured.
5. How its functionality is validated.
6. What problems were encountered and how they were resolved.

Evidence should support implementation claims.

Examples include:

- Network topology diagrams.
- Interface and VLAN configurations.
- Firewall rule screenshots.
- Connectivity test results.
- Packet captures.
- Security alerts.
- Investigation results.
- Service health information.

Sensitive information such as credentials, private keys and personal data must never be published.

---

## Technology Stack

The intended technology stack includes:

- **Virtualization:** Oracle VirtualBox
- **Firewall:** OPNsense
- **Switching:** Linux Bridge
- **Operating Systems:** Ubuntu Server and Windows
- **Network IDS/IPS:** Suricata
- **SIEM:** Wazuh
- **Identity Management:** Active Directory / FreeIPA
- **Automation:** Ansible
- **Documentation:** Markdown
- **Architecture Diagrams:** Mermaid
- **Version Control:** Git

Technology choices may evolve as implementation requirements are validated.

---

## Project Evolution

OpenSecLab originated as a Linux-based networking laboratory.

The original implementation focused on learning and demonstrating:

- IP addressing.
- Routing.
- IPv4 forwarding.
- Firewall configuration.
- Network segmentation.
- NAT.
- DNS and DHCP investigation.

As the project developed, its objectives expanded towards a more comprehensive enterprise network and cybersecurity environment.

The new architecture represents a deliberate redesign based on the knowledge gained from the original implementation.

The original work and development history are preserved in this repository.

See [Original Project History](history/original-project.md).

---

## Project Philosophy

OpenSecLab is intended to be a practical engineering environment, not a collection of installed tools.

Every major component should have a clear architectural purpose.

Every network connection should have a reason.

Every security policy should be validated.

Every important implementation should have supporting evidence.

The ultimate goal is to build an environment that can be understood, tested, maintained, and demonstrated as a coherent enterprise system.

---

## Repository

**GitHub:** [Alph0nso/OpenSecLab](https://github.com/Alph0nso/OpenSecLab)

OpenSecLab is an ongoing personal engineering and learning project.