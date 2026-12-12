# OpenSecLab Communication Matrix

## 1. Purpose

This document defines the intended communication policies between the six network security zones in OpenSecLab.

It translates the network segmentation and security architecture into explicit traffic requirements.

The matrix will serve as the reference for:

- OPNsense firewall rule implementation.
- Inter-VLAN access control.
- Application communication requirements.
- Administrative access restrictions.
- Security validation and testing.

> **Status:** Proposed policy. These rules have not yet been implemented or validated.

---

## 2. Network Zones

| VLAN | Zone | Subnet | Gateway |
|---|---|---|---|
| 10 | LAN | `192.168.10.0/24` | `192.168.10.1` |
| 20 | DEV | `192.168.20.0/24` | `192.168.20.1` |
| 30 | DMZ | `192.168.30.0/24` | `192.168.30.1` |
| 40 | MGMT | `192.168.40.0/24` | `192.168.40.1` |
| 50 | SERVER | `192.168.50.0/24` | `192.168.50.1` |
| 60 | SOC | `192.168.60.0/24` | `192.168.60.1` |

All inter-zone communication is expected to pass through OPNsense.

---

## 3. Policy Principles

The firewall policy follows these principles:

1. **Default deny:** Unapproved inter-zone traffic is blocked.
2. **Least privilege:** Systems receive only the network access they require.
3. **Explicit authorization:** Required communication must have a documented purpose.
4. **Management isolation:** Privileged interfaces are accessible only through approved management paths.
5. **Database isolation:** Database services are not directly accessible from ordinary user or DMZ networks.
6. **Centralized monitoring:** Security telemetry is delivered to the SOC.
7. **Logging:** Important allowed and denied traffic should be logged where appropriate.

A successful connection must not be assumed merely because two systems have IP connectivity.

---

## 4. Inter-Zone Communication Matrix

Legend:

- **ALLOW:** Communication is permitted when restricted to approved services.
- **RESTRICTED:** Only specifically documented systems and services may communicate.
- **DENY:** Direct communication is not permitted by the intended policy.

| Source | LAN | DEV | DMZ | MGMT | SERVER | SOC |
|---|---|---|---|---|---|---|
| LAN | Internal | DENY | RESTRICTED | DENY | RESTRICTED | RESTRICTED |
| DEV | DENY | Internal | RESTRICTED | DENY | RESTRICTED | RESTRICTED |
| DMZ | RESTRICTED | DENY | Internal | DENY | RESTRICTED | RESTRICTED |
| MGMT | RESTRICTED | RESTRICTED | RESTRICTED | Internal | RESTRICTED | RESTRICTED |
| SERVER | RESTRICTED | RESTRICTED | RESTRICTED | RESTRICTED | Internal | RESTRICTED |
| SOC | RESTRICTED | RESTRICTED | RESTRICTED | RESTRICTED | RESTRICTED | Internal |

The table describes zone-level intent. It does not authorize unrestricted access between every host in two zones.

The specific policies below determine the permitted communication.

---

## 5. Infrastructure Services

### 5.1 DNS

Internal systems require access to the designated DNS service.

| Source | Destination | Service | Policy |
|---|---|---|---|
| LAN | Ubuntu-Core | DNS | ALLOW |
| DEV | Ubuntu-Core | DNS | ALLOW |
| DMZ | Ubuntu-Core | DNS | RESTRICTED |
| MGMT | Ubuntu-Core | DNS | ALLOW |
| SERVER | Ubuntu-Core | DNS | ALLOW |
| SOC | Ubuntu-Core | DNS | ALLOW |

The initial DNS server is planned at:

`192.168.50.10`

Both UDP and TCP DNS traffic must be considered.

### 5.2 DHCP

DHCP is required for systems configured to obtain addresses dynamically.

DHCP broadcasts do not normally cross Layer 3 boundaries.

The implementation must therefore use an appropriate DHCP service on each client VLAN or a correctly configured DHCP relay.

The final DHCP placement will be documented before deployment.

### 5.3 NTP

Systems should use an approved time source.

Centralized time synchronization is important because accurate timestamps are required for correlating firewall, endpoint, and intrusion-detection events.

---

## 6. User and Development Access

### 6.1 LAN

LAN systems represent ordinary employee endpoints.

Permitted access:

- Internal DNS.
- Approved NTP.
- Approved application services.
- Required Wazuh agent communication.
- Approved outbound Internet access.

Not permitted:

- Direct database access.
- Administrative interfaces.
- Unrestricted development network access.
- Unapproved server management services.

### 6.2 DEV

The development zone is separated from ordinary user endpoints.

Permitted access:

- Internal DNS and NTP.
- Approved development services.
- Required application testing endpoints.
- Required Wazuh agent communication.
- Approved outbound Internet access.

Development systems must not receive unrestricted access to production-like infrastructure.

---

## 7. DMZ Communication

The DMZ contains systems intended to provide services to other network zones.

Proposed systems:

| System | Address | Role |
|---|---|---|
| Ubuntu-Web | `192.168.30.10` | Web service |
| Ubuntu-Proxy | `192.168.30.20` | Reverse proxy |

### Intended Communication

| Source | Destination | Purpose | Policy |
|---|---|---|---|
| Approved clients | Ubuntu-Proxy | Application access | ALLOW |
| Ubuntu-Proxy | Ubuntu-App | Backend application traffic | RESTRICTED |
| Ubuntu-App | Ubuntu-DB | Database communication | RESTRICTED |
| DMZ systems | Ubuntu-Core | Required infrastructure services | RESTRICTED |
| DMZ systems | Wazuh | Endpoint telemetry | RESTRICTED |
| DMZ systems | MGMT | Direct management access | DENY |

### Database Protection

The database must not be directly accessible from:

- LAN clients.
- DEV clients.
- DMZ web systems.
- DMZ proxy systems.

Only the application server should receive the specifically required database access.

The actual database service and port will be documented when the application stack is selected.

---

## 8. Management Access

The management zone contains:

| System | Address | Role |
|---|---|---|
| Admin-Workstation | `192.168.40.10` | Administrative workstation |
| Ubuntu-Jump | `192.168.40.20` | Administrative jump host |

Management access must be explicitly authorized.

Examples of intended access include:

- Admin workstation to OPNsense management interface.
- Admin workstation to Linux infrastructure management services.
- Jump host to approved server administration interfaces.
- Admin workstation to Wazuh Dashboard.

Ordinary LAN, DEV, and DMZ systems must not directly access privileged management interfaces.

Administrative access should be logged and restricted to necessary protocols.

---

## 9. SOC Communication

The SOC is a monitoring destination, not a transit network.

Its primary purpose is to receive and analyze security telemetry.

### Expected Telemetry

| Source | Destination | Information |
|---|---|---|
| Linux endpoints | Wazuh | Endpoint events |
| Windows endpoints | Wazuh | Windows security events |
| Internal servers | Wazuh | System and service events |
| DMZ systems | Wazuh | Endpoint security events |
| OPNsense | Wazuh | Firewall logs |
| Suricata | Wazuh | Network detection alerts |

### Access Restrictions

- Wazuh Dashboard access is restricted to approved management systems.
- Endpoint agents communicate with the Wazuh server using the required configured ports.
- SOC systems must not become an unrestricted route between other VLANs.
- SOC management access must follow the management security policy.

The exact ports and protocols will be recorded during integration.

---

## 10. WAN and Internet Access

Internet access is controlled through OPNsense.

The intended policy is:

- Approved user and development systems may access required external services.
- Server and DMZ outbound access is restricted to documented requirements.
- Management systems receive only necessary external access.
- SOC outbound access is restricted to operational requirements such as approved updates.
- Unsolicited inbound WAN connections are denied by default.

No internal lab service should be exposed directly to the public Internet as part of the initial implementation.

---

## 11. Firewall Rule Implementation Guidelines

The communication matrix describes policy intent, not a final list of firewall rules.

During implementation:

1. Define network aliases for VLAN subnets and important hosts.
2. Define service aliases for required protocols and ports.
3. Create rules on the appropriate OPNsense interfaces.
4. Place specific rules before broader rules.
5. Enable logging for important security decisions.
6. Test both permitted and prohibited communication.
7. Document the resulting behavior.

Remember that OPNsense is stateful: return traffic for an established permitted connection is handled by the firewall state table.

Rules must be designed around the direction in which traffic enters the firewall interface.

---

## 12. Security Validation Plan

The following tests will be performed after the firewall is configured.

| Test | Expected Result |
|---|---|
| LAN to approved application service | Allowed |
| LAN to database | Blocked |
| LAN to management interface | Blocked |
| DEV to unauthorized LAN service | Blocked |
| DEV to approved development service | Allowed |
| DMZ proxy to approved application backend | Allowed |
| DMZ to database directly | Blocked |
| Application server to approved database service | Allowed |
| Admin workstation to approved management interface | Allowed |
| Ordinary LAN client to Wazuh Dashboard | Blocked |
| Authorized management client to Wazuh Dashboard | Allowed |
| Unsolicited inbound WAN traffic | Blocked |

Each test must record:

- Source system.
- Destination system.
- Protocol and port.
- Expected result.
- Actual result.
- Relevant firewall log or test evidence.

---

## 13. Policy Review

The communication matrix must be updated whenever:

- A new network zone is introduced.
- A system changes security classification.
- An application requires a new communication path.
- A firewall policy is modified.
- A security validation identifies an architectural issue.

Every exception should have a documented purpose.

Unnecessary permissions should be removed rather than retained for convenience.

---

## 14. Related Documentation

- [Architecture Overview](README.md)
- [IP Addressing Plan](ip-addressing.md)
- [Network Zones](network-zones.md)
- [Security Architecture](security-architecture.md)
- [Network Topology](topology.mmd)