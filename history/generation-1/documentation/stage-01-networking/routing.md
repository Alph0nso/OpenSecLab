# IP Routing

## 1. Overview

IP routing is the process of forwarding packets between different IP networks.

In OpenSecLab, the Ubuntu-Lab virtual machine acts as the central router. It connects two isolated internal networks and a VirtualBox NAT network.

The router uses Linux IPv4 forwarding to move packets between these networks. Firewall rules determine which forwarded traffic is permitted.

## 2. Routing Architecture

The router has three network interfaces:

| Interface | IPv4 address | Connected network |
|---|---|---|
| enp0s3 | 10.0.2.15/24 | VirtualBox NAT |
| enp0s8 | 192.168.10.1/24 | LAB-LAN |
| enp0s9 | 192.168.20.1/24 | LAB-DEV |

The internal clients use the router as their default gateway.

- Ubuntu-Client: `192.168.10.1`
- Ubuntu-Client2: `192.168.20.1`

## 3. Routing Table

Linux maintains a routing table to determine where packets should be sent.

The router automatically creates connected routes for networks assigned to its interfaces. It also receives a default route through its VirtualBox NAT interface.

The expected logical routes are:

| Destination | Next hop / interface |
|---|---|
| 192.168.10.0/24 | Directly connected, enp0s8 |
| 192.168.20.0/24 | Directly connected, enp0s9 |
| 10.0.2.0/24 | Directly connected, enp0s3 |
| Default route | 10.0.2.2 via enp0s3 |

The default route is used when no more specific route matches the destination.

Actual routing information can be inspected using:

```bash
ip route
```

## 4. IPv4 Forwarding

A Linux system normally does not forward IPv4 packets between interfaces when acting as an ordinary host.

To make Ubuntu-Lab function as a router, IPv4 forwarding was enabled.

The kernel setting is:

```text
net.ipv4.ip_forward=1
```

The configuration is persisted in:

```text
/etc/sysctl.d/99-openseclab-router.conf
```

The active value can be checked with:

```bash
sysctl net.ipv4.ip_forward
```

An output value of `1` indicates that IPv4 forwarding is enabled.

Enabling forwarding allows the kernel to route eligible packets. It does not automatically permit every packet: the firewall's FORWARD chain still applies.

## 5. Packet Flow Between Internal Networks

Consider a packet sent from Ubuntu-Client (`192.168.10.10`) towards Ubuntu-Client2 (`192.168.20.10`).

1. Ubuntu-Client checks whether the destination belongs to its local subnet.
2. Because `192.168.20.10` is outside `192.168.10.0/24`, the client selects its default gateway.
3. The client sends the Ethernet frame to the router's LAB-LAN interface.
4. Ubuntu-Lab receives the packet through `enp0s8`.
5. The kernel identifies the outgoing route through `enp0s9`.
6. The FORWARD firewall chain evaluates the packet.
7. The explicit segmentation policy blocks this inter-network traffic.

This demonstrates the difference between having a valid route and being allowed to use it.

## 6. Packet Flow Towards the Internet

Consider Ubuntu-Client sending a packet to `1.1.1.1`.

1. The client determines that `1.1.1.1` is outside its local subnet.
2. It sends the packet to its default gateway, `192.168.10.1`.
3. Ubuntu-Lab receives the packet on `enp0s8`.
4. The routing table selects the default route through `enp0s3`.
5. The FORWARD chain evaluates the packet and permits eligible new outbound traffic.
6. The POSTROUTING NAT rule applies masquerading to the outgoing packet.
7. The packet leaves through the VirtualBox NAT interface.
8. Return traffic is handled using connection tracking and the corresponding firewall rules.

The same general process applies to Ubuntu-Client2 through `enp0s9`.

## 7. Routing and Firewall Relationship

Routing and firewalling have different responsibilities.

**Routing** determines the appropriate outgoing interface and next hop.

**Firewalling** determines whether the packet is permitted to be forwarded.

In OpenSecLab, Linux has routes connecting both internal networks, but explicit firewall rules prevent direct forwarding between them.

This is intentional: the router can identify a path without allowing traffic to use that path.

## 8. Verification

Routing was investigated using several commands.

### Inspect interface addresses

```bash
ip -br addr
```

This displays the interfaces and their assigned addresses.

### Inspect the routing table

```bash
ip route
```

This shows connected routes and the default route.

### Check a routing decision

```bash
ip route get 1.1.1.1
```

This asks the kernel which route it would select for the destination.

### Check IPv4 forwarding

```bash
sysctl net.ipv4.ip_forward
```

This confirms whether IPv4 forwarding is enabled.

### Test connectivity

The lab tested:

- Connectivity from each client to its gateway.
- Blocked communication between LAB-LAN and LAB-DEV.
- Outbound connectivity from both internal networks.
- Connectivity after router reboot.

The tests confirmed that routing, firewall enforcement, and outbound connectivity behaved as intended.

## 9. Configuration Persistence

IPv4 forwarding was configured through a persistent sysctl configuration file rather than relying only on a temporary runtime setting.

The configuration was checked after reboot to confirm that the router retained its forwarding capability.

Firewall persistence is covered separately in the [Firewall Documentation](firewall.md).

## 10. Limitations

The current routing implementation focuses on IPv4.

The router does not currently provide IPv6 forwarding between the internal networks. IPv6 forwarding and corresponding firewall policy would need to be designed and tested before IPv6 routing could be considered supported.

The lab also uses static routes created automatically from directly connected interfaces, plus a default route supplied by VirtualBox NAT. It does not currently implement a dynamic routing protocol such as OSPF.

## 11. Related Documentation

- [Stage 1 Overview](README.md)
- [Network Addressing](network-addressing.md)
- [Firewall](firewall.md)
- [NAT](nat.md)
- [Historical project architecture](../../../original-project.md)
- [Routing and NAT Lab Record](../../labs/stage-01-networking/05-routing-and-nat.md)