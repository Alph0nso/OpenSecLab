# Network Addressing

## 1. Overview

Network addressing identifies devices and allows them to communicate across an IP network.

OpenSecLab uses static IPv4 addressing across two isolated internal networks. Each network has its own subnet, and the Ubuntu-Lab router provides the default gateway for both.

This document explains the addressing scheme, subnet allocation, interface configuration, and gateway design used in Stage 1.

## 2. Network Address Plan

The lab contains three network segments:

| Network | Subnet | Purpose |
|---|---|---|
| VirtualBox NAT | 10.0.2.0/24 | External connectivity for the router |
| LAB-LAN | 192.168.10.0/24 | Internal client network |
| LAB-DEV | 192.168.20.0/24 | Development client network |

The two internal networks use different IPv4 subnets to create separate Layer 3 networks.

## 3. Interface Address Allocation

### Ubuntu-Lab — Router

| Interface | Address | Role |
|---|---|---|
| enp0s3 | 10.0.2.15/24 | External NAT interface |
| enp0s8 | 192.168.10.1/24 | LAB-LAN gateway |
| enp0s9 | 192.168.20.1/24 | LAB-DEV gateway |

### Ubuntu-Client

| Interface | Address | Role |
|---|---|---|
| enp0s8 | 192.168.10.10/24 | LAB-LAN client |

Default gateway: `192.168.10.1`

DNS resolver: `1.1.1.1`

### Ubuntu-Client2

| Interface | Address | Role |
|---|---|---|
| enp0s3 | 192.168.20.10/24 | LAB-DEV client |

Default gateway: `192.168.20.1`

## 4. Understanding the /24 Subnet

The `/24` notation is CIDR notation. It indicates that the first 24 bits of the IPv4 address identify the network portion.

The equivalent subnet mask is:

`255.255.255.0`

For example:

`192.168.10.10/24`

- Network address: `192.168.10.0`
- Usable host range: `192.168.10.1` – `192.168.10.254`
- Broadcast address: `192.168.10.255`
- Subnet mask: `255.255.255.0`

The same subnet structure applies to `192.168.20.0/24`.

Each internal subnet supports 254 usable IPv4 host addresses. This is sufficient for the current small virtual lab.

## 5. Why Separate Subnets?

LAB-LAN and LAB-DEV use different subnets:

- LAB-LAN: `192.168.10.0/24`
- LAB-DEV: `192.168.20.0/24`

This means devices on the two networks are not directly on the same IP subnet.

When a client needs to communicate with a destination outside its own subnet, it sends the packet to its configured default gateway.

The router then makes the forwarding decision and applies the firewall policy.

Separate subnets provide the foundation for routing and network segmentation.

## 6. Default Gateway Design

Each internal client uses the router interface on its own subnet as its default gateway.

| Client | Default gateway |
|---|---|
| Ubuntu-Client | 192.168.10.1 |
| Ubuntu-Client2 | 192.168.20.1 |

For example, when Ubuntu-Client communicates with `1.1.1.1`, it determines that the destination is outside `192.168.10.0/24`.

It therefore sends the packet to `192.168.10.1`.

The destination IP remains `1.1.1.1`; the Ethernet frame is addressed to the router's MAC address on LAB-LAN.

## 7. Static Addressing

The internal clients use manually configured static IPv4 addresses.

Static addressing was selected because:

- The lab has a small number of devices.
- The network topology is stable.
- Predictable addresses make routing and firewall rules easier to understand.
- No internal DHCP server is required for the current design.

The router's internal interfaces also use static addresses because they act as the gateways for the two networks.

## 8. Configuration Management

Network interface configuration is managed through Netplan on Ubuntu.

The router has three interfaces, while each client has one internal interface.

The configuration is designed to persist across reboots.

See the architecture document for the detailed Netplan configuration:

[Historical project architecture](../../../original-project.md)

## 9. Verification

Addressing was verified using interface and routing-table inspection.

Useful commands include:

```bash
ip -br addr
ip route
ip route get 1.1.1.1
```

These commands show:

- Assigned interface addresses and interface state.
- Connected network routes and default gateways.
- The route and outgoing interface selected for a destination.

Connectivity tests were also performed to verify that clients could reach their gateways and external destinations.

## 10. Limitations and Future Improvements

The current design uses static addressing for all internal clients.

A future extension could introduce an internal DHCP service to automate address assignment as the number of clients grows.

Static addressing would still be appropriate for infrastructure components such as routers and servers.

IPv6 addressing and forwarding are also outside the current Stage 1 implementation scope.

## 11. Related Documentation

- [Stage 1 Overview](README.md)
- [Historical project architecture](../../../original-project.md)
- [Routing](routing.md)
- [DHCP Investigation](../../labs/stage-01-networking/04-dhcp-investigation.md)