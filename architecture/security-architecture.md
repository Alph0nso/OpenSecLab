# OpenSecLab Security Architecture

## 1. Purpose

This document defines the security architecture of OpenSecLab.

It describes the security technologies, their responsibilities, integration points, and the principles used to protect the enterprise environment.

The architecture follows a defense-in-depth approach, combining network security, endpoint monitoring, centralized logging, and controlled administrative access.

> **Status:** Proposed design. Security components and integrations will be implemented and validated incrementally.

---

## 2. Security Architecture Overview

OpenSecLab uses several complementary security components.

| Security Layer | Technology | Primary Responsibility |
|---|---|---|
| Network Perimeter | OPNsense | Network access control and traffic filtering |
| Network Segmentation | VLANs | Logical separation of network zones |
| Network Detection | Suricata | Network traffic inspection and threat detection |
| Endpoint Monitoring | Wazuh Agent | Endpoint security telemetry |
| Centralized Monitoring | Wazuh | Security event collection and analysis |
| Administrative Security | MGMT VLAN | Restricted privileged access |
| Infrastructure Security | Linux security controls | Host-level protection |

Each component addresses a different aspect of the security architecture.

No single component is expected to provide complete protection.

---

## 3. Perimeter Security — OPNsense

**Technology:** OPNsense

**Network Role:** Central Layer 3 gateway and firewall.

OPNsense is responsible for controlling communication between the enterprise network zones and external networks.

### Responsibilities

- WAN connectivity.
- Inter-VLAN routing.
- Stateful firewall enforcement.
- Network address translation.
- Access control between security zones.
- Firewall event logging.
- Integration with network intrusion detection.

### Security Model

The firewall follows a default-deny approach for inter-zone communication.

Traffic is permitted only when an explicit policy allows it.

Examples:

- LAN clients may access approved application services.
- Development systems may access explicitly authorized infrastructure.
- DMZ systems may access approved backend services.
- Administrative systems may access approved management interfaces.
- Ordinary user systems may not access privileged management interfaces.

The detailed rules will be maintained in the firewall policy documentation.

---

## 4. Network Segmentation

**Technology:** IEEE 802.1Q VLANs

The network is divided into six security zones:

| VLAN | Zone | Security Purpose |
|---|---|---|
| 10 | LAN | Employee endpoints |
| 20 | DEV | Development systems |
| 30 | DMZ | Restricted external-facing services |
| 40 | MGMT | Privileged administration |
| 50 | SERVER | Internal infrastructure |
| 60 | SOC | Security monitoring |

Segmentation reduces unnecessary communication and creates clearly defined security boundaries.

However, VLAN separation alone is not sufficient.

Inter-VLAN traffic must pass through OPNsense, where security policies are enforced.

---

## 5. Network Intrusion Detection — Suricata

**Technology:** Suricata

**Deployment:** Integrated with OPNsense.

Suricata is responsible for inspecting selected network traffic and identifying patterns associated with suspicious or potentially malicious activity.

### Responsibilities

- Network traffic inspection.
- Signature-based detection.
- Protocol analysis.
- Security alert generation.
- Network event logging.

### Detection Architecture

Suricata will initially operate in IDS mode.

This allows us to validate:

- Interface visibility.
- Traffic coverage.
- Alert generation.
- Detection accuracy.
- False-positive behavior.

After successful validation, IPS functionality can be evaluated.

### Important Consideration

Suricata can only inspect traffic visible to the interfaces and monitoring configuration selected for it.

Installing Suricata does not automatically provide visibility into every VLAN or every communication path.

The inspection design must therefore be tested and documented.

---

## 6. Centralized Security Monitoring — Wazuh

**Technology:** Wazuh

**Deployment:** Dedicated all-in-one monitoring server in VLAN 60.

The Wazuh platform provides centralized collection and analysis of security events.

### Components

| Component | Responsibility |
|---|---|
| Wazuh Manager | Agent communication, event analysis and alert generation |
| Wazuh Indexer | Storage and indexing of security data |
| Wazuh Dashboard | Security monitoring and investigation interface |
| Wazuh Agents | Endpoint telemetry collection |

### Monitored Systems

The intended monitored environment includes:

- Employee workstations.
- Development systems.
- Internal infrastructure servers.
- DMZ systems.
- Application servers.
- Database servers.
- Selected Windows endpoints.

### Monitoring Capabilities

The planned monitoring scope includes:

- Authentication events.
- System security events.
- File integrity monitoring.
- Endpoint configuration visibility.
- Security alerts.
- Centralized log analysis.

Wazuh will provide a centralized view of the security state of monitored systems.

---

## 7. Security Event Collection

OpenSecLab will collect security information from multiple sources.

| Source | Information | Destination |
|---|---|---|
| Linux endpoints | System and authentication events | Wazuh |
| Windows endpoints | Windows security events | Wazuh |
| Linux servers | System and service events | Wazuh |
| OPNsense | Firewall events | Wazuh |
| Suricata | Network detection alerts | Wazuh |

Endpoint telemetry will be collected using Wazuh agents where supported.

Network-device and Suricata events will be integrated using appropriate log-forwarding methods.

The exact integration methods will be documented during implementation.

---

## 8. Security Operations Architecture

The SOC is a centralized monitoring environment.

It receives security telemetry from different parts of the enterprise network.

```text
        LAN ENDPOINTS
              |
              v
          WAZUH AGENT
              |
              |
        DEV ENDPOINTS
              |
              v
          WAZUH AGENT
              |
              |
       INTERNAL SERVERS
              |
              v
          WAZUH AGENT
              |
              |
        DMZ SYSTEMS
              |
              v
          WAZUH AGENT
              |
              v
      +------------------+
      |   WAZUH MANAGER  |
      |                  |
      | Event Analysis   |
      | Alert Generation |
      +--------+---------+
               |
               v
      +------------------+
      |  WAZUH INDEXER   |
      +--------+---------+
               |
               v
      +------------------+
      | WAZUH DASHBOARD  |
      +------------------+

      OPNsense Firewall Logs
                 |
                 v
           Log Integration
                 |
                 v
           WAZUH MANAGER

        Suricata Alerts
                 |
                 v
           Log Integration
                 |
                 v
           WAZUH MANAGER
```

The monitoring architecture is separate from the normal application traffic path.

Wazuh receives telemetry without acting as the network gateway.

---

## 9. Administrative Security

Administrative access is separated into VLAN 40.

The management environment contains:

- Administrative workstation.
- Jump host.
- Approved infrastructure management interfaces.

### Security Requirements

- Administrative interfaces must not be accessible from ordinary user networks.
- Management access must originate from authorized systems.
- Privileged access should be logged.
- Administrative credentials must be protected.
- Access should follow least-privilege principles.
- Monitoring interfaces must be restricted.

The management zone is treated as a privileged environment and must receive stronger access controls than ordinary endpoint networks.

---

## 10. Defense in Depth

OpenSecLab uses multiple security layers.

| Layer | Security Control | Security Objective |
|---|---|---|
| Network | VLAN segmentation | Separate network environments |
| Perimeter | OPNsense | Control network communication |
| Network Detection | Suricata | Identify suspicious network activity |
| Endpoint | Wazuh Agent | Collect endpoint security events |
| Central Monitoring | Wazuh | Analyze and investigate security events |
| Administration | MGMT VLAN | Restrict privileged access |
| Infrastructure | Host security controls | Protect individual systems |

These layers complement one another.

For example, a network firewall may block unauthorized communication, while endpoint monitoring can provide additional information about activity occurring on a monitored host.

---

## 11. Security Validation Requirements

Security components must be validated before they are considered operational.

| Component | Validation Requirement |
|---|---|
| OPNsense | Verify permitted and denied network traffic |
| VLANs | Verify network separation |
| Suricata | Verify visibility and detection alerts |
| Wazuh Agents | Verify endpoint enrollment and event collection |
| Wazuh Manager | Verify event processing |
| Wazuh Dashboard | Verify monitoring visibility and access restrictions |
| Log Integration | Verify firewall and Suricata events reach Wazuh |
| Management Network | Verify unauthorized management access is restricted |

Evidence will be stored in the corresponding project evidence directories.

---

## 12. Future Security Extensions

The following capabilities may be introduced after the core security architecture is operational:

- Vulnerability management.
- Certificate management.
- Centralized authentication.
- Automated security response.
- Configuration compliance monitoring.
- Additional network visibility.
- Backup and recovery monitoring.
- Security incident reporting.

These additions will be evaluated according to their architectural value.

---

## 13. Related Documentation

- [Architecture Overview](README.md)
- [IP Addressing Plan](ip-addressing.md)
- [Network Zones](network-zones.md)
- [Network Topology](topology.mmd)
- [Communication Matrix](communication-matrix.md)