# OpenSecLab Network Zones

## 1. Purpose

This document defines the network zones used in the OpenSecLab enterprise environment.

Each zone represents a group of systems with similar operational responsibilities and security requirements.

Network segmentation limits unnecessary communication, reduces the impact of compromised systems, and allows security policies to be enforced at clearly defined boundaries.

The six zones are connected through a VLAN-aware Layer 2 switching infrastructure, with OPNsense providing inter-VLAN routing and firewall enforcement.

> **Status:** Proposed architecture. Network zones have not yet been deployed in the new environment.

---

## 2. Zone Overview

| VLAN | Zone | Subnet | Security Classification |
|---|---|---|---|
| 10 | LAN | `192.168.10.0/24` | Internal User |
| 20 | DEV | `192.168.20.0/24` | Internal Development |
| 30 | DMZ | `192.168.30.0/24` | Restricted External-Facing |
| 40 | MGMT | `192.168.40.0/24` | Privileged Management |
| 50 | SERVER | `192.168.50.0/24` | Protected Infrastructure |
| 60 | SOC | `192.168.60.0/24` | Security Operations |

Security classifications describe the intended trust boundaries, not an assumption that every system inside a zone is automatically trustworthy.

---

## 3. VLAN 10 — LAN

**Network:** `192.168.10.0/24`  
**Gateway:** `192.168.10.1`  
**VLAN ID:** `10`

### Purpose

The LAN zone represents ordinary organizational employee devices.

It provides access to approved internal applications, network services, and external resources.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Ubuntu-Client | `192.168.10.10` | Employee workstation |

Additional Windows or Linux endpoints may be introduced later.

### Security Requirements

- LAN devices must not directly access the database.
- Access to internal applications must follow approved firewall policies.
- DNS and NTP access must be permitted as required.
- Administrative interfaces must not be generally accessible.
- Endpoint security events should be forwarded to Wazuh.
- Access to the SOC dashboard must be restricted.

### Trust Boundary

LAN devices are treated as standard user endpoints.

They are not trusted with unrestricted access to infrastructure or administrative systems.

---

## 4. VLAN 20 — DEV

**Network:** `192.168.20.0/24`  
**Gateway:** `192.168.20.1`  
**VLAN ID:** `20`

### Purpose

The DEV zone contains development systems used for software development, testing, and related engineering activities.

It is separated from ordinary user devices and protected infrastructure.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Ubuntu-Dev | `192.168.20.10` | Developer workstation |

### Security Requirements

- Development systems must not have unrestricted access to LAN.
- Access to application development services must be explicitly permitted.
- Database access must be restricted to approved development requirements.
- Administrative access must originate from the management environment.
- Endpoint security events should be collected centrally.

### Trust Boundary

Development systems may require additional software and testing tools.

They must therefore be treated as a separate security zone rather than automatically trusted because they belong to the organization.

---

## 5. VLAN 30 — DMZ

**Network:** `192.168.30.0/24`  
**Gateway:** `192.168.30.1`  
**VLAN ID:** `30`

### Purpose

The DMZ hosts services designed to communicate with external clients or other less-trusted networks.

It acts as a controlled boundary between external-facing services and internal infrastructure.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Ubuntu-Web | `192.168.30.10` | Web server |
| Ubuntu-Proxy | `192.168.30.20` | Reverse proxy |

### Security Requirements

- DMZ systems must not initiate unrestricted connections to internal networks.
- Access to backend application services must be explicitly authorized.
- Direct database access must be denied.
- Administrative access must use controlled management paths.
- Relevant service and security events must be collected.
- Public-facing services must not expose management interfaces.

### Trust Boundary

The DMZ is considered a restricted zone.

Even if a service is intentionally accessible to external clients, that does not grant it trust or unrestricted access to internal systems.

---

## 6. VLAN 40 — MGMT

**Network:** `192.168.40.0/24`  
**Gateway:** `192.168.40.1`  
**VLAN ID:** `40`

### Purpose

The management zone provides controlled administrative access to network devices, servers, and infrastructure.

It separates privileged administrative activity from normal user traffic.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Admin-Workstation | `192.168.40.10` | Administrative workstation |
| Ubuntu-Jump | `192.168.40.20` | Administrative jump host |

### Security Requirements

- Administrative interfaces should only be accessible from authorized management systems.
- Access to network devices must be restricted.
- Privileged access should be logged.
- Ordinary user networks must not directly access management interfaces.
- Administrative credentials must be handled securely.
- Management access to Wazuh must be restricted to authorized administrators.

### Trust Boundary

MGMT is a privileged environment.

Compromise of an administrative system could affect multiple infrastructure components, so this zone requires particularly strict access controls.

---

## 7. VLAN 50 — SERVER

**Network:** `192.168.50.0/24`  
**Gateway:** `192.168.50.1`  
**VLAN ID:** `50`

### Purpose

The SERVER zone contains internal infrastructure and application backend systems.

These services support the operation of the wider enterprise environment.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Ubuntu-Core | `192.168.50.10` | DNS, DHCP and NTP |
| Ubuntu-App | `192.168.50.20` | Application backend |
| Ubuntu-DB | `192.168.50.30` | Database server |

### Security Requirements

- Server-to-server communication must be limited to required services.
- Database access must be restricted to approved application systems.
- DMZ systems must only access explicitly authorized backend services.
- LAN and DEV must not receive unrestricted server access.
- Administrative access must originate from MGMT.
- Server events must be collected centrally.

### Trust Boundary

The SERVER zone contains important internal services.

Its systems must be protected from unnecessary access originating from user and external-facing networks.

---

## 8. VLAN 60 — SOC

**Network:** `192.168.60.0/24`  
**Gateway:** `192.168.60.1`  
**VLAN ID:** `60`

### Purpose

The SOC zone hosts the centralized security monitoring infrastructure.

It receives and processes security telemetry from endpoints, servers, and network security components.

### Proposed Systems

| System | Address | Purpose |
|---|---|---|
| Wazuh-All-in-One | `192.168.60.10` | SIEM and security monitoring |

### Security Requirements

- Wazuh agents must communicate with the monitoring platform through explicitly authorized policies.
- Firewall and Suricata logs must be forwarded through approved integration methods.
- The dashboard must only be accessible through authorized management access.
- Security monitoring systems must not be exposed unnecessarily to ordinary user networks.
- Monitoring availability and system health must be maintained.

### Trust Boundary

SOC contains security monitoring infrastructure.

It receives telemetry from other network zones but is not an inline traffic-forwarding network.

Wazuh does not need to sit between endpoints and their destinations to monitor them.

---

## 9. Inter-Zone Security Model

All six zones are connected through the OPNsense firewall.

The intended security model is:

| Source | Destination | Intended Policy |
|---|---|---|
| LAN | DEV | Deny |
| LAN | DMZ | Only approved services |
| LAN | MGMT | Deny |
| LAN | SERVER | Only approved services |
| LAN | SOC | Agent communication only, where required |
| DEV | LAN | Deny |
| DEV | DMZ | Only approved services |
| DEV | MGMT | Deny |
| DEV | SERVER | Only approved services |
| DEV | SOC | Agent communication only, where required |
| DMZ | LAN | Deny |
| DMZ | DEV | Deny |
| DMZ | MGMT | Deny |
| DMZ | SERVER | Approved backend communication only |
| DMZ | SOC | Approved monitoring communication only |
| MGMT | Other Zones | Authorized administrative access |
| SERVER | Other Zones | Explicitly required service communication |
| SOC | Other Zones | Monitoring and administration requirements only |

The exact permitted protocols and ports will be documented in the communication matrix and implemented through OPNsense firewall policies.

---

## 10. Architectural Considerations

### Separate Security Zones

The six VLANs provide logical separation, but VLANs alone do not enforce complete security.

Inter-VLAN communication must be controlled by OPNsense.

### Monitoring Is Not Transit

The SOC collects security events without becoming a mandatory forwarding point for normal application traffic.

### Management Is Privileged

The management network should remain isolated from ordinary endpoint networks.

### DMZ Is Not an Internal Trusted Network

DMZ systems must be treated as less trusted, even when they are maintained by the organization.

### Future Expansion

Additional VLANs may be introduced if new requirements justify separate security boundaries.

Examples include:

- Backup infrastructure.
- Dedicated voice networks.
- Guest wireless networks.
- Storage infrastructure.
- Additional application tiers.

---

## 11. Related Documentation

- [Architecture Overview](README.md)
- [IP Addressing Plan](ip-addressing.md)
- [Network Topology](topology.mmd)
- [Security Architecture](security-architecture.md)
- [Communication Matrix](communication-matrix.md)