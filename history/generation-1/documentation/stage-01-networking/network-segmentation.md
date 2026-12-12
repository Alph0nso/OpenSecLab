# Network Segmentation

## 1. Overview

Network segmentation is the practice of dividing a network into smaller, separate network segments. Each segment can have its own addressing scheme, devices, and access policies.

The purpose is to control communication between groups of devices rather than allowing every device to communicate freely.

In OpenSecLab, segmentation separates the general client network from the development network.

The two networks are connected through a Linux router, which enforces the communication policy using IPv4 firewall rules.

## 2. Why segmentation is used

Without segmentation, devices connected to the same network may have broad access to one another.

This can create unnecessary exposure. For example, a compromised device could potentially communicate with other systems on the network.

Segmentation helps to:

- Separate systems according to their purpose.
- Restrict unnecessary communication.
- Reduce the potential impact of a compromised device.
- Apply different security policies to different network segments.
- Make network traffic easier to monitor and investigate.

Segmentation does not automatically make a network secure. The router or other network controls must enforce the intended access policy.

## 3. OpenSecLab network design

OpenSecLab currently contains two internal IPv4 networks.

| Network | Subnet | Purpose |
|---|---|---|
| LAB-LAN | `192.168.10.0/24` | General client network |
| LAB-DEV | `192.168.20.0/24` | Development client network |

The Ubuntu router connects both networks through separate interfaces.

| Router interface | Network | Address |
|---|---|---|
| `enp0s8` | LAB-LAN | `192.168.10.1/24` |
| `enp0s9` | LAB-DEV | `192.168.20.1/24` |

Each client uses the router interface in its own subnet as its default gateway.

The router also has a separate NAT-facing interface that provides outbound internet connectivity through VirtualBox NAT.

## 4. How communication is controlled

The router performs IPv4 forwarding between network interfaces.

However, forwarding is not automatically permitted just because the router has a route to the destination network.

OpenSecLab uses a default-deny forwarding policy:

```bash
-P FORWARD DROP
```

This means forwarded traffic is denied unless a rule explicitly permits it.

The firewall policy has three important parts:

1. Traffic travelling between LAB-LAN and LAB-DEV is denied.
2. Traffic belonging to established or related connections is permitted, subject to the earlier segmentation rules.
3. New connections from either internal network towards the NAT-facing interface are permitted.

This allows both networks to access the internet while preventing direct communication between the two internal segments.

The detailed firewall rules are documented in [Firewall Configuration](firewall.md).

## 5. Expected communication policy

| Source | Destination | Expected result |
|---|---|---|
| LAB-LAN | LAB-DEV | Blocked |
| LAB-DEV | LAB-LAN | Blocked |
| LAB-LAN | Internet | Allowed |
| LAB-DEV | Internet | Allowed |
| Windows host | Router SSH management port | Allowed through configured VirtualBox port forwarding |

The SSH management connection is different from client-to-client forwarding. It terminates on the router itself rather than passing through the router's FORWARD chain.

## 6. Verification

Segmentation must be tested in both directions. Blocking traffic from LAB-LAN to LAB-DEV does not automatically prove that the reverse direction is blocked.

The following checks were performed:

- Tested connectivity from the LAB-LAN client to the LAB-DEV client.
- Tested connectivity from the LAB-DEV client to the LAB-LAN client.
- Confirmed that both clients could reach an external IP address.
- Confirmed that DNS resolution worked from the clients.
- Inspected firewall rule counters to verify that segmentation rules were matching traffic.

The results were consistent with the intended policy:

- Inter-network communication was blocked in both directions.
- Both internal networks retained outbound internet connectivity.
- DNS resolution continued to work.

## 7. Limitations

The current implementation provides IPv4 segmentation between two VirtualBox internal networks.

It does not currently implement:

- VLAN-based segmentation.
- A dedicated management network.
- A DMZ.
- Separate security policies for individual devices within each subnet.
- IPv6 forwarding and equivalent IPv6 firewall policies.

The current firewall policy should not be interpreted as complete host hardening. The router's INPUT and OUTPUT chains have separate policies and are not configured with the same default-deny policy.

## 8. Future improvements

Possible improvements include:

- Introducing VLANs to explore segmentation at Layer 2.
- Creating a dedicated management network.
- Adding a DMZ for isolated services.
- Applying more granular access rules between individual systems.
- Implementing IPv6 forwarding and firewall controls if IPv6 is introduced into the internal networks.
- Integrating network monitoring to observe traffic between segments.

## 9. Key takeaways

- Network segmentation divides a network into separate security zones.
- A router can connect separate IP networks while firewall rules control communication between them.
- A default-deny forwarding policy prevents unapproved traffic from crossing the router.
- Both directions of inter-network communication must be tested.
- Segmentation and internet access can coexist through carefully defined firewall and NAT policies.

OpenSecLab demonstrates these principles using two isolated VirtualBox networks connected through a Linux router.