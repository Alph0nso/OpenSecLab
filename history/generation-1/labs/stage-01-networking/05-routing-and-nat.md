# Lab 05 — Inter-Subnet Routing and NAT

## 1. Objective

Configure Ubuntu-Lab to route between two isolated virtual networks and provide controlled outbound internet access. Investigate IPv4 forwarding, NAT, DNS, firewall segmentation, and persistence.

## 2. Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Router | Ubuntu-Lab |
| Router NAT interface | `enp0s3` — `10.0.2.15/24` |
| Router LAB-LAN interface | `enp0s8` — `192.168.10.1/24` |
| Router LAB-DEV interface | `enp0s9` — `192.168.20.1/24` |
| LAB-LAN subnet | `192.168.10.0/24` |
| LAB-DEV subnet | `192.168.20.0/24` |
| Client 1 | `192.168.10.10/24`, gateway `192.168.10.1` |
| Client 2 | `192.168.20.10/24`, gateway `192.168.20.1` |
| Client addressing | Static on both internal networks |
| Client DNS resolver | `1.1.1.1`, configured directly on clients |
| FORWARD firewall | Default deny; inter-subnet forwarding blocked; outbound internet access allowed |

## 3. Experiment

### 3.1 Network configuration

Two separate VirtualBox internal networks were configured: LAB-LAN (`192.168.10.0/24`) and LAB-DEV (`192.168.20.0/24`). Ubuntu-Lab has an interface on each network. Each client uses a static address and the corresponding router interface as its gateway. DHCP is not configured for the internal networks.

Netplan was used to configure static addresses, default routes, and the client DNS resolver.

### 3.2 IPv4 forwarding

IPv4 forwarding was enabled on Ubuntu-Lab and made persistent in `/etc/sysctl.d/99-openseclab-router.conf`:

```ini
net.ipv4.ip_forward=1
```

The setting was applied with `sudo sysctl --system`.

### 3.3 Firewall and outbound NAT

The FORWARD firewall uses a default-deny policy. Forwarding between LAB-LAN and LAB-DEV is blocked, while outbound internet forwarding is allowed. NAT masquerading on `enp0s3` lets internal clients access the internet through Ubuntu-Lab:

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

`iptables-persistent` preserves firewall rules across reboots. The rules were saved with `sudo netfilter-persistent save` and the saved IPv4 rules are in `/etc/iptables/rules.v4`.

### 3.4 Connectivity and DNS validation

Internet connectivity was verified from both clients with `ping -c 4 8.8.8.8`. DNS resolution was verified with `ping -c 4 google.com`. Each client is configured to query `1.1.1.1` directly.

The firewall blocks forwarding between LAB-LAN and LAB-DEV. Inter-subnet client communication is not an allowed Stage 1 path.

### 3.5 SSH jump-host access

SSH access from the Windows host through Ubuntu-Lab to both clients was recorded as successful. The documented commands are:

```powershell
ssh -J ubuntu@127.0.0.1:2222 ubuntu2@192.168.10.10
ssh -J ubuntu@127.0.0.1:2222 ubuntu2@192.168.20.10
```

### 3.6 Packet-capture validation

DNS traffic was captured on Ubuntu-Lab's LAB-LAN interface (`enp0s8`) while Ubuntu-Client queried `1.1.1.1`. The capture showed a query from `192.168.10.10` to `1.1.1.1:53` and the corresponding reply from `1.1.1.1:53` to the client. Because capture was taken on the LAN interface, it shows the client address before outbound NAT.

Representative lines from the capture:

```text
192.168.10.10.36734 > 1.1.1.1.53: 13333+ A? google.com.
1.1.1.1.53 > 192.168.10.10.36734: 13333 1/0/0 A 142.251.221.174
192.168.10.10.44343 > 1.1.1.1.53: 58520+ AAAA? google.com.
1.1.1.1.53 > 192.168.10.10.44343: 58520 1/0/0 AAAA 2404:6800:4007:830::200e
```

## 4. Observations

- LAB-LAN and LAB-DEV use separate `/24` subnets with static client addresses.
- IPv4 forwarding was enabled on Ubuntu-Lab.
- The default-deny FORWARD firewall blocks inter-subnet forwarding and allows outbound internet access.
- Both clients reached `8.8.8.8` with no packet loss in the recorded check.
- Both clients resolved `google.com` using `1.1.1.1`.
- DNS packet capture on `enp0s8` showed the query and response before NAT.
- IPv4 forwarding, NAT, and firewall configuration persisted after a router reboot.
- SSH access to both clients through Ubuntu-Lab was recorded as successful.

## 5. Technical explanation

### IPv4 forwarding

Linux does not normally forward IPv4 packets between interfaces unless forwarding is enabled. `net.ipv4.ip_forward=1` allows Ubuntu-Lab to route between interfaces, subject to its FORWARD firewall policy.

### Default gateway

A default gateway is the next hop for destinations outside a client's local subnet. Client 1 uses `192.168.10.1`; Client 2 uses `192.168.20.1`.

### Firewall and NAT

The default-deny FORWARD policy blocks traffic routed between the internal subnets. Permitted outbound traffic can leave through `enp0s3`, where masquerading uses the router's external interface address. Return traffic is handled by connection tracking.

### DNS and packet capture

Clients send DNS requests directly to `1.1.1.1`; Ubuntu-Lab routes and NATs that traffic but does not act as their DNS server. Capturing on `enp0s8` shows the request before outbound NAT, so its source remains `192.168.10.10`.

## 6. Conclusion

Ubuntu-Lab routes traffic from two isolated internal subnets toward the internet. IPv4 forwarding, outbound NAT, and a default-deny FORWARD firewall provide internet access while blocking inter-subnet forwarding. Static client addressing and direct DNS use of `1.1.1.1` were documented. Forwarding, NAT, and firewall persistence were verified after reboot, and DNS packet capture showed the client query and response.

## 7. Learning outcomes

- Configured static IPv4 addresses and default gateways using Netplan.
- Enabled persistent IPv4 forwarding.
- Configured outbound NAT and a default-deny forwarding policy.
- Documented inter-subnet blocking while permitting internet access.
- Verified internet connectivity and DNS through `1.1.1.1`.
- Validated DNS packet flow with tcpdump and identified the capture point before NAT.
- Verified forwarding, NAT, and firewall persistence after reboot.
- Kept internal DHCP, internal DNS, IPv6 forwarding, VLANs, and a management network as future extensions.

---

*This report documents an experiment conducted in the OpenSecLab virtual network environment.*
