# Network Address Translation (NAT)

## 1. Overview

Network Address Translation (NAT) modifies IP packet addressing as traffic passes through a router.

OpenSecLab uses IPv4 masquerading to provide outbound internet connectivity to its two internal networks.

The Ubuntu-Lab router translates the source addresses of internal clients when their traffic leaves through the VirtualBox NAT interface.

This allows multiple internal devices to share the router's external network connection.

## 2. Why NAT Is Used

The lab contains two internal networks:

- LAB-LAN: `192.168.10.0/24`
- LAB-DEV: `192.168.20.0/24`

These networks use private IPv4 addresses.

The router's external interface, `enp0s3`, connects to the VirtualBox NAT network and has the address `10.0.2.15/24`.

NAT allows traffic originating from the internal networks to reach external destinations while translating the source address to the router's outgoing interface address.

## 3. NAT Architecture

| Interface | Address | Purpose |
|---|---|---|
| enp0s3 | 10.0.2.15/24 | External NAT interface |
| enp0s8 | 192.168.10.1/24 | LAB-LAN |
| enp0s9 | 192.168.20.1/24 | LAB-DEV |

Both internal networks use the router as their default gateway.

The router performs routing, firewall filtering, and NAT as separate operations.

## 4. Masquerading

OpenSecLab uses the `MASQUERADE` target in the NAT table's POSTROUTING chain.

The implemented rule is:

```bash
-A POSTROUTING -o enp0s3 -j MASQUERADE
```

This rule applies source NAT to packets leaving through `enp0s3`.

The MASQUERADE target uses the outgoing interface's current IPv4 address as the translated source address.

In this lab, that address is `10.0.2.15`.

Masquerading is useful when the outgoing interface address may change, as can happen with dynamically assigned addresses.

## 5. Understanding the POSTROUTING Chain

The POSTROUTING chain belongs to the NAT table.

It processes packets after the routing decision has selected an outgoing interface.

This is why the NAT rule specifies:

```text
-o enp0s3
```

Only packets leaving through the router's external-facing interface match this interface condition.

The rule does not itself decide whether forwarding is allowed. That decision is handled by the filter table's FORWARD chain.

## 6. Outbound Packet Flow

Consider Ubuntu-Client sending traffic to `1.1.1.1`.

Before NAT:

| Field | Value |
|---|---|
| Source IP | 192.168.10.10 |
| Destination IP | 1.1.1.1 |

The router receives the packet through `enp0s8`.

After routing and firewall evaluation, the packet leaves through `enp0s3`.

After masquerading:

| Field | Value |
|---|---|
| Source IP | 10.0.2.15 |
| Destination IP | 1.1.1.1 |

The destination address remains unchanged.

The same general process applies to traffic originating from LAB-DEV.

## 7. Connection Tracking and Return Traffic

Linux connection tracking maintains information about network connections.

When an outbound connection is translated, the router tracks the relevant connection information and NAT mapping.

When the corresponding response returns, connection tracking allows the router to associate it with the original internal client and reverse the address translation.

The firewall also permits corresponding ESTABLISHED and RELATED traffic.

This is how multiple internal clients can share the external interface without losing the association between outbound traffic and its return traffic.

## 8. NAT and Firewall Relationship

NAT and firewalling are related but have different responsibilities.

**Firewalling:**
- Controls whether forwarded packets are allowed.
- Enforces network segmentation.
- Uses the filter table's FORWARD chain.

**NAT:**
- Translates packet addresses.
- Provides source-address translation for outbound traffic.
- Uses the NAT table's POSTROUTING chain.

A NAT rule does not automatically authorize traffic. The firewall must still permit forwarding.

## 9. Verification

NAT behaviour was verified through outbound connectivity tests and packet observation.

### Inspect NAT rules

```bash
sudo iptables -t nat -L -n -v
```

This displays NAT rules and their packet and byte counters.

### Inspect the saved ruleset

```bash
sudo iptables-save -t nat
```

This displays the active NAT table in saved-rule format.

### Observe traffic before NAT

On the router's LAB-LAN interface:

```bash
sudo tcpdump -ni enp0s8 'host 1.1.1.1'
```

Traffic observed here should show the internal client as the source address.

### Observe traffic after NAT

On the router's external interface:

```bash
sudo tcpdump -ni enp0s3 'host 1.1.1.1'
```

For forwarded traffic from LAB-LAN, the outgoing packet should show the router's translated source address, `10.0.2.15`.

The destination remains `1.1.1.1`.

These observations demonstrate the difference between the packet's source address before and after source NAT.

## 10. Configuration Persistence

The NAT rule is stored with the persistent IPv4 firewall configuration.

The rules are saved in:

```text
/etc/iptables/rules.v4
```

The `netfilter-persistent` service restores the saved configuration during startup.

The NAT configuration was checked after reboot, and outbound connectivity was tested again.

## 11. Limitations

The current implementation uses IPv4 masquerading for outbound connectivity.

It does not implement:

- IPv6 NAT or IPv6 forwarding.
- Port forwarding to internal services.
- Destination NAT for internal service publishing.
- Multiple external uplinks or failover.
- Advanced NAT logging and monitoring.

These features are outside the current Stage 1 scope.

## 12. Related Documentation

- [Stage 1 Overview](README.md)
- [Network Addressing](network-addressing.md)
- [IP Routing](routing.md)
- [Firewall](firewall.md)
- [Historical project architecture](../../../original-project.md)
- [Routing and NAT Lab Record](../../labs/stage-01-networking/05-routing-and-nat.md)