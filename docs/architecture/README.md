# OpenSecLab Architecture

This directory contains the architectural design of OpenSecLab.

It defines the intended enterprise network structure, addressing scheme, network segmentation, security boundaries, and communication requirements.

The architecture serves as the reference for all infrastructure implementation.

> **Status:** Architecture design in progress. The documents in this directory describe the target design unless explicitly marked as implemented and validated.

---

## 1. Architecture Overview

OpenSecLab is designed as a segmented enterprise network with centralized perimeter security and dedicated infrastructure and security operations zones.

The architecture consists of:

- A virtualized WAN connection.
- A centralized OPNsense firewall.
- A VLAN-aware Layer 2 switching infrastructure.
- Six logically separated network zones.
- Dedicated DMZ and internal server infrastructure.
- A restricted management environment.
- A centralized Security Operations Center.

OPNsense provides inter-VLAN routing and enforces network security policies.

The Layer 2 switching infrastructure provides connectivity between network segments using IEEE 802.1Q VLAN tagging.

Security monitoring operates independently of the normal traffic path, collecting telemetry from endpoints, infrastructure, and security devices.

---

## 2. Architecture Documents

| Document | Description |
|---|---|
| [Network Topology](topology.mmd) | Complete logical network topology |
| [IP Addressing](ip-addressing.md) | Subnets, gateways and address allocation |
| [Network Zones](network-zones.md) | Purpose and responsibilities of each VLAN |
| [Security Architecture](security-architecture.md) | Security components and architectural principles |
| [Communication Matrix](communication-matrix.md) | Permitted and restricted communication between zones |

These documents collectively define the intended network architecture.

---

## 3. Network Zones

The target architecture contains six network zones.

| VLAN | Zone | Subnet | Gateway |
|---|---|---|---|
| 10 | LAN | `192.168.10.0/24` | `192.168.10.1` |
| 20 | DEV | `192.168.20.0/24` | `192.168.20.1` |
| 30 | DMZ | `192.168.30.0/24` | `192.168.30.1` |
| 40 | MGMT | `192.168.40.0/24` | `192.168.40.1` |
| 50 | SERVER | `192.168.50.0/24` | `192.168.50.1` |
| 60 | SOC | `192.168.60.0/24` | `192.168.60.1` |

All six gateways are intended to be configured as VLAN interfaces on OPNsense.

---

## 4. Core Network Components

### 4.1 Perimeter Firewall

**Technology:** OPNsense

Responsibilities:

- WAN connectivity.
- Inter-VLAN routing.
- Stateful traffic filtering.
- Network address translation.
- Firewall logging.
- Suricata integration.

### 4.2 Layer 2 Switching

**Technology:** Linux Bridge

Responsibilities:

- VLAN-aware Layer 2 forwarding.
- 802.1Q trunking.
- Access-port connectivity.
- VLAN separation.

The Linux switching implementation must be validated with VirtualBox before the complete environment is deployed.

### 4.3 Security Monitoring

**Technologies:** Wazuh and Suricata

Responsibilities:

- Endpoint security monitoring.
- Centralized event collection.
- Network intrusion detection.
- Security alert analysis.
- Investigation and reporting.

Wazuh operates as a monitoring platform, not as an inline network firewall.

---

## 5. Traffic Architecture

The architecture uses OPNsense as the central Layer 3 routing and policy enforcement point.

The general traffic path is:

```text
Source Network
      |
      v
Linux Layer 2 Switch
      |
      v
OPNsense Firewall
      |
      v
Destination Network
```

Communication between network zones must pass through the firewall.

The switching layer must not provide an alternative path that bypasses the intended security boundaries.

### Application Traffic

The intended application flow is:

```text
LAN Client
    |
    v
OPNsense
    |
    v
DMZ Reverse Proxy / Web Tier
    |
    v
OPNsense
    |
    v
Application Backend
    |
    v
Database
```

Each connection requires an explicitly authorized firewall policy.

### Security Telemetry

Security monitoring follows a separate logical path:

```text
Endpoints and Servers
        |
        v
   Wazuh Agents
        |
        v
   Wazuh Manager
        |
        v
   Wazuh Dashboard
```

OPNsense firewall logs and Suricata alerts will also be integrated into centralized monitoring.

---

## 6. Security Design Principles

The architecture follows these principles:

1. **Segmentation:** Separate systems according to their security and operational responsibilities.
2. **Least Privilege:** Allow only necessary communication.
3. **Default Deny:** Deny inter-zone traffic unless explicitly authorized.
4. **Defense in Depth:** Use complementary security controls.
5. **Centralized Monitoring:** Collect security telemetry for investigation.
6. **Controlled Administration:** Restrict privileged access to the management environment.
7. **Verification:** Validate security controls through documented tests.

---

## 7. Architecture Implementation Status

The architecture is developed in stages.

| Component | Target Technology | Status |
|---|---|---|
| Perimeter Firewall | OPNsense | Planned |
| VLAN Switching | Linux Bridge | Planned |
| LAN | VLAN 10 | Planned |
| DEV | VLAN 20 | Planned |
| DMZ | VLAN 30 | Planned |
| Management | VLAN 40 | Planned |
| Server Infrastructure | VLAN 50 | Planned |
| Security Operations | VLAN 60 | Planned |
| SIEM | Wazuh | Planned |
| IDS/IPS | Suricata | Planned |

A component should only be marked implemented after configuration and successful validation.

---

## 8. Design and Change Management

Architectural changes should be documented rather than silently introduced.

For significant changes, record:

- The original design.
- The problem or requirement prompting the change.
- The proposed modification.
- The expected impact.
- The validation performed.
- The final decision.

This ensures the architecture remains understandable as the project evolves.

---

## 9. Related Documentation

- [Project Overview](../README.md)
- [Infrastructure](../infrastructure/README.md)
- [Security](../security/README.md)
- [Technical Documentation](../documentation/README.md)
- [Project History](../history/original-project.md)