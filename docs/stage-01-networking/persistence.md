# Network Configuration Persistence

## 1. Overview

Network configuration persistence ensures that important network settings remain active after a system restart.

A network that works only until the next reboot is not reliably configured. Routers and other infrastructure systems must be able to restore their required configuration automatically.

In OpenSecLab, persistence was configured for the Ubuntu router's network interfaces, IPv4 forwarding, and firewall rules.

## 2. What needs to persist?

The router requires several settings to operate correctly:

| Component | Purpose | Persistence method |
|---|---|---|
| Network interfaces | Assigns addresses to router interfaces | Netplan |
| IPv4 forwarding | Allows the router to forward packets | sysctl configuration |
| Firewall rules | Enforces the forwarding security policy | netfilter-persistent |
| NAT rules | Allows internal clients to access the internet | netfilter-persistent |

Each component has a separate configuration mechanism.

## 3. Network interface configuration

OpenSecLab uses Netplan to configure the router's network interfaces.

The configuration is stored under:

```text
/etc/netplan/
```

The router has three interfaces:

- `enp0s3` obtains its address through DHCP from VirtualBox NAT.
- `enp0s8` uses the static address `192.168.10.1/24`.
- `enp0s9` uses the static address `192.168.20.1/24`.

Netplan applies these settings during system startup.

This ensures that the router's interfaces return with their intended addressing configuration after a reboot.

## 4. IPv4 forwarding persistence

Linux does not necessarily enable IPv4 forwarding by default.

The router requires forwarding to move packets between its internal networks and the NAT-facing interface.

The setting is:

```text
net.ipv4.ip_forward=1
```

It is stored in:

```text
/etc/sysctl.d/99-openseclab-router.conf
```

The configuration can be inspected using:

```bash
cat /etc/sysctl.d/99-openseclab-router.conf
```

The active value can be checked using:

```bash
sysctl net.ipv4.ip_forward
```

Expected output:

```text
net.ipv4.ip_forward = 1
```

The configuration file allows the setting to be restored when the system loads its sysctl configuration during startup.

## 5. Firewall and NAT persistence

OpenSecLab uses `iptables` with the `nf_tables` backend.

Firewall and NAT rules are saved using `netfilter-persistent`.

The saved IPv4 rules are stored in:

```text
/etc/iptables/rules.v4
```

To inspect the saved rules:

```bash
sudo cat /etc/iptables/rules.v4
```

To save the current rules:

```bash
sudo netfilter-persistent save
```

The service is enabled so that saved rules are restored during startup.

Its status can be inspected using:

```bash
systemctl status netfilter-persistent
```

The service being enabled is important because saving rules alone does not guarantee that they will automatically be restored after a reboot.

## 6. Verification after reboot

Persistence was tested by restarting the router and checking whether its network configuration and security policy were restored.

The verification covered:

| Check | Expected result |
|---|---|
| Router interface addresses | Correct addresses restored |
| IPv4 forwarding | Value remains `1` |
| Firewall forwarding policy | Default policy remains DROP |
| Inter-network traffic | Blocked in both directions |
| Outbound internet access | Available from both internal networks |
| DNS resolution | Working from internal clients |
| SSH management access | Still available through configured port forwarding |

The tests confirmed that the required Stage 1 configuration survived a router reboot.

## 7. Troubleshooting

### IPv4 forwarding is disabled

Inspect the active setting:

```bash
sysctl net.ipv4.ip_forward
```

If the value is `0`, inspect the persistent configuration:

```bash
cat /etc/sysctl.d/99-openseclab-router.conf
```

### Firewall rules disappear after reboot

Check whether the service is enabled:

```bash
systemctl is-enabled netfilter-persistent
```

Inspect the saved rules:

```bash
sudo cat /etc/iptables/rules.v4
```

Also compare the saved configuration with the currently active rules:

```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

### Network interfaces have unexpected addresses

Inspect the active interface configuration:

```bash
ip -br address
```

Then inspect the Netplan configuration:

```bash
ls -l /etc/netplan/
```

Compare the active addresses with the intended topology.

## 8. Limitations

The persistence configuration covers the current IPv4 Stage 1 implementation.

It does not establish that every possible network setting or service is persistent. Future additions, such as DHCP, internal DNS, IPv6 forwarding, or VLAN configuration, will require their own configuration and verification.

## 9. Key takeaways

- Persistent configuration allows infrastructure to recover after a reboot.
- Netplan manages network interface configuration.
- sysctl manages kernel settings such as IPv4 forwarding.
- netfilter-persistent restores saved firewall and NAT rules.
- A configuration should be tested after reboot rather than assumed to be persistent.

OpenSecLab uses these mechanisms to restore its router configuration and maintain the intended network architecture after a restart.