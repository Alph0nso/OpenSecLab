# OpenSecLab Network Architecture

## 1. Overview

OpenSecLab uses Oracle VirtualBox internal networks and an Ubuntu-Lab router VM. The router connects two separate IPv4 subnets to the internet through its VirtualBox NAT interface.

## 2. Network topology

| Machine | Interface | Network | Address |
|---|---|---|---|
| Ubuntu-Lab | `enp0s3` | VirtualBox NAT | `10.0.2.15/24` |
| Ubuntu-Lab | `enp0s8` | LAB-LAN | `192.168.10.1/24` |
| Ubuntu-Lab | `enp0s9` | LAB-DEV | `192.168.20.1/24` |
| Ubuntu Client 1 | Internal adapter | LAB-LAN | `192.168.10.10/24` (static) |
| Ubuntu Client 2 | Internal adapter | LAB-DEV | `192.168.20.10/24` (static) |

```text
Internet
   |
VirtualBox NAT
   |
Ubuntu-Lab enp0s3 (10.0.2.15)
   |
Default-deny FORWARD firewall + outbound NAT
   |                                      |
enp0s8 (192.168.10.1)                enp0s9 (192.168.20.1)
   |                                      |
LAB-LAN 192.168.10.0/24               LAB-DEV 192.168.20.0/24
   |                                      |
Client 1 192.168.10.10                Client 2 192.168.20.10
```

## 3. Network components and policy

- **LAB-LAN:** Isolated VirtualBox Internal Network, subnet `192.168.10.0/24`.
- **LAB-DEV:** Isolated VirtualBox Internal Network, subnet `192.168.20.0/24`.
- **Ubuntu-Lab:** IPv4 forwarding is enabled to route client traffic through the firewall.
- **Forward firewall:** The FORWARD chain uses a default-deny policy. Forwarding between LAB-LAN and LAB-DEV is blocked; outbound internet access from the internal networks is permitted.
- **Outbound NAT:** Masquerading on `enp0s3` provides internet access to internal clients.
- **DNS:** Clients are configured to use the external resolver `1.1.1.1` directly; Ubuntu-Lab does not provide internal DNS for them.
- **Address assignment:** Both clients use static addresses. Internal DHCP is a future extension.

IPv4 forwarding, NAT, and firewall persistence were verified after reboot. DNS packet capture on `enp0s8` showed a client query from `192.168.10.10` to `1.1.1.1` and its response. This capture was taken before outbound NAT.

## 4. Current capabilities

Stage 1 documents two internal subnets, IPv4 routing, default-deny forwarding with inter-subnet blocking, outbound NAT, static client addressing, DNS through `1.1.1.1`, post-reboot persistence, and packet-capture validation.

## 5. Future development

Potential extensions include internal DHCP, internal DNS, IPv6 forwarding, VLANs, a dedicated management network, security monitoring, and automated network investigations. These are not implemented in Stage 1.

---

*OpenSecLab is an evolving educational project. This document will be updated as the lab architecture develops.*
