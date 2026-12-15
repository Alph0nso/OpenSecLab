# Stage 1 — Network Infrastructure

## 1. Overview

Stage 1 establishes the foundational network infrastructure for OpenSecLab. The objective was to build an isolated, segmented virtual network capable of routing traffic between internal networks while enforcing security boundaries and providing controlled internet access.

The environment was built using three Ubuntu Server virtual machines in VirtualBox. One machine acts as the central router and firewall, while the other two act as clients on separate internal networks.

This stage provides the network foundation for future security monitoring, traffic analysis, and automation work.

## 2. Objectives

The main objectives were to:

- Build an isolated virtual network environment.
- Configure a Linux-based router with multiple network interfaces.
- Divide the environment into separate internal networks.
- Configure static IPv4 addressing and default gateways.
- Enable inter-network routing while enforcing network segmentation.
- Provide outbound internet connectivity through NAT.
- Apply persistent firewall and network configurations.
- Investigate network protocols and verify infrastructure behaviour.

## 3. Network Architecture

The environment consists of three virtual machines:

| Virtual machine | Role | Network |
|---|---|---|
| Ubuntu-Lab | Router and firewall | NAT, LAB-LAN, LAB-DEV |
| Ubuntu-Client | Internal client | LAB-LAN |
| Ubuntu-Client2 | Development client | LAB-DEV |

### Network addressing

| Network interface | Address | Purpose |
|---|---|---|
| Router — enp0s3 | 10.0.2.15/24 | VirtualBox NAT |
| Router — enp0s8 | 192.168.10.1/24 | LAB-LAN gateway |
| Router — enp0s9 | 192.168.20.1/24 | LAB-DEV gateway |
| Ubuntu-Client | 192.168.10.10/24 | LAB-LAN client |
| Ubuntu-Client2 | 192.168.20.10/24 | LAB-DEV client |

The internal networks use separate IPv4 subnets:

- LAB-LAN: `192.168.10.0/24`
- LAB-DEV: `192.168.20.0/24`

The router provides the default gateway for both networks.

See [Historical project architecture](../../../original-project.md) for the detailed interface configuration and topology.

## 4. Routing and Traffic Flow

The Ubuntu-Lab machine acts as the central Layer 3 router.

IPv4 forwarding allows it to route packets between its connected networks.

When an internal client communicates with an external destination:

1. The client determines that the destination is outside its local subnet.
2. It sends the packet to its default gateway.
3. The router receives the packet on the corresponding internal interface.
4. Firewall rules determine whether forwarding is permitted.
5. Outbound NAT translates the internal source address when traffic leaves through the NAT interface.
6. Return traffic is tracked and forwarded back to the originating client.

## 5. Network Segmentation and Firewall Policy

LAB-LAN and LAB-DEV are separate networks.

The router enforces a default-deny policy for forwarded IPv4 traffic. Explicit rules permit established and related return traffic and allow new outbound connections from both internal networks to the internet.

Direct forwarding between LAB-LAN and LAB-DEV is explicitly denied in both directions.

This provides basic network segmentation and limits unnecessary communication between the two internal environments.

The router's INPUT and OUTPUT policies remain ACCEPT. The default-deny policy described here applies to the FORWARD chain.

## 6. Outbound Network Address Translation

The lab uses IPv4 masquerading on the router's external-facing NAT interface.

Internal clients use private IPv4 addresses. When their traffic exits through the router's NAT interface, masquerading translates the source address to the router's outgoing interface address.

Connection tracking allows corresponding return traffic to reach the correct internal client.

This provides outbound internet connectivity without exposing the internal client addresses directly to the upstream network.

## 7. Addressing and DNS

Both internal clients use statically configured IPv4 addresses.

Their default gateways point to the router:

- LAB-LAN gateway: `192.168.10.1`
- LAB-DEV gateway: `192.168.20.1`

The clients use Cloudflare's public DNS resolver at `1.1.1.1`.

There is currently no dedicated internal DHCP or DNS server. The DHCP investigation documented in the lab records concerns the VirtualBox NAT interface, not an internal DHCP service.

## 8. Configuration Persistence

Network and firewall configurations were made persistent so that the environment would retain its intended behaviour after a router reboot.

This includes:

- Persistent network interface configuration through Netplan.
- Persistent IPv4 forwarding configuration through sysctl.
- Saved IPv4 firewall and NAT rules.
- Enabled firewall rule restoration through netfilter-persistent.

Persistence was verified through reboot testing and subsequent connectivity checks.

## 9. Verification and Testing

The completed infrastructure was tested to confirm its intended behaviour.

| Test | Expected result | Outcome |
|---|---|---|
| LAB-LAN to router | Reachable | Passed |
| LAB-DEV to router | Reachable | Passed |
| LAB-LAN to LAB-DEV | Blocked | Passed |
| LAB-DEV to LAB-LAN | Blocked | Passed |
| LAB-LAN to internet | Reachable | Passed |
| LAB-DEV to internet | Reachable | Passed |
| External DNS resolution | Successful | Passed |
| SSH management access | Available | Passed |
| Configuration persistence | Survives reboot | Passed |

Packet-level investigations were also conducted for ARP, ICMP, DNS, and DHCP.

See the [Stage 1 lab records](../../labs/stage-01-networking/) for the practical investigation details.

## 10. Current Limitations

The current implementation intentionally focuses on foundational IPv4 networking.

Known limitations and features not yet implemented include:

- No internal DHCP server.
- No dedicated internal DNS service.
- No IPv6 forwarding or IPv6 firewall policy between internal networks.
- No VLAN-based segmentation.
- No dedicated management network.
- No DMZ.

These are potential future extensions rather than failures of the current implementation.

## 11. Knowledge-base

- [Network addressing](network-addressing.md)
- [Routing](routing.md)
- [Firewall](firewall.md)
- [NAT](nat.md)
- [DNS](dns.md)
- [DHCP](dhcp.md)
- [Network segmentation](network-segmentation.md)
- [Configuration persistence](persistence.md)

## 12. Future Development

Stage 1 provides the network foundation for subsequent OpenSecLab development.

Future stages will build on this infrastructure by introducing:

- Centralized security monitoring.
- Endpoint telemetry and log collection.
- SIEM-based alerting and investigation.
- Network and system automation.
- Integrated security monitoring and incident-response workflows.

## 13. Related Documentation

- [Historical project architecture](../../../original-project.md)
- [Network Topology Diagram](../../diagrams/network-topology.mmd)
- [Stage 1 Practical Lab Records](../../labs/stage-01-networking/)