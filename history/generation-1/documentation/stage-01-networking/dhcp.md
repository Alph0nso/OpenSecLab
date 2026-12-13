# Dynamic Host Configuration Protocol (DHCP)

## 1. Overview

The Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration to devices joining an IP network.

Instead of manually configuring every client, a DHCP server can assign:

- IPv4 addresses.
- Subnet masks.
- Default gateways.
- DNS resolver addresses.
- Lease durations.

During Stage 1, DHCP was investigated on the VirtualBox NAT network. The internal LAB-LAN and LAB-DEV networks use static addressing and do not currently have an internal DHCP server.

## 2. DHCP in OpenSecLab

DHCP is present in the lab through the VirtualBox NAT network.

| Component | DHCP configuration |
|---|---|
| Ubuntu-Lab enp0s3 | Address obtained through VirtualBox NAT DHCP |
| Ubuntu-Lab enp0s8 | Static address: 192.168.10.1/24 |
| Ubuntu-Lab enp0s9 | Static address: 192.168.20.1/24 |
| Ubuntu-Client | Static address: 192.168.10.10/24 |
| Ubuntu-Client2 | Static address: 192.168.20.10/24 |
| Internal DHCP server | Not implemented |

The router's external interface receives its network configuration through the VirtualBox NAT environment.

The two internal clients use manually configured addresses.

## 3. How DHCP Works

DHCP commonly uses a four-step process known as DORA.

### Discover

The client broadcasts a DHCPDISCOVER message to locate available DHCP servers.

### Offer

A DHCP server responds with a DHCPOFFER containing proposed network configuration.

### Request

The client sends a DHCPREQUEST to indicate which offered configuration it wants to use.

### Acknowledgement

The server responds with DHCPACK, confirming the address assignment and configuration.

This process allows a client to obtain network configuration without manually entering every setting.

## 4. DHCP Ports

DHCP for IPv4 uses UDP:

| Component | UDP port |
|---|---:|
| DHCP server | 67 |
| DHCP client | 68 |

The client commonly begins the discovery process before it has an assigned IPv4 address.

This is why DHCP discovery can use broadcast communication.

## 5. DHCP Investigation

The DHCP investigation focused on the router's external NAT interface.

The router uses DHCP to obtain its external network configuration from the VirtualBox NAT environment.

The interface can be inspected using:

```bash
ip -br addr
```

The routing table can be inspected using:

```bash
ip route
```

These commands help identify the assigned address and default gateway.

## 6. Observing DHCP Traffic

DHCP traffic can be inspected with `tcpdump`.

For the router's external interface:

```bash
sudo tcpdump -ni enp0s3 'udp port 67 or udp port 68'
```

This filter captures packets using the standard DHCPv4 client and server ports.

The capture can be used to investigate DHCP communication, including discovery and configuration assignment when those exchanges occur during the observation period.

A capture started after an address has already been assigned may not show the original DORA exchange. A fresh DHCP exchange would need to occur while capturing to observe the complete sequence.

## 7. Static Addressing vs DHCP

OpenSecLab uses static addressing on its internal networks.

This was selected because the current environment contains a small number of fixed virtual machines.

| Static addressing | DHCP |
|---|---|
| Addresses are configured manually | Addresses are assigned automatically |
| Predictable for fixed infrastructure | Convenient for larger client networks |
| Requires manual changes when addresses change | Centralizes address assignment |
| Suitable for the current small lab | Useful for future expansion |

Static addressing is not inherently less secure or incorrect. The appropriate choice depends on the network's size and operational requirements.

A larger environment could use DHCP for client devices while retaining static addresses or reservations for infrastructure.

## 8. Why There Is No Internal DHCP Server

The current Stage 1 design does not require an internal DHCP service.

Both internal clients have fixed addresses, and the router's internal interfaces have static gateway addresses.

This keeps the initial network design straightforward and allows the project to focus on routing, segmentation, firewalling, and NAT.

An internal DHCP server could be introduced as a future extension.

## 9. Verification

The following commands help inspect the current DHCP-related configuration.

### Inspect interface addresses

```bash
ip -br addr
```

### Inspect the DHCP client service

```bash
systemctl status systemd-networkd
```

This checks the network management service, not whether a DHCP server exists.

### Inspect DHCP lease information

On systems using systemd-networkd:

```bash
networkctl status enp0s3
```

This can display interface and DHCP-related status information.

### Observe DHCP packets

```bash
sudo tcpdump -ni enp0s3 'udp port 67 or udp port 68'
```

These checks help distinguish the router's externally assigned DHCP configuration from the statically configured internal networks.

## 10. Limitations and Future Improvements

The current implementation has no internal DHCP server.

Possible future improvements include:

- Deploying a DHCP service for LAB-LAN and LAB-DEV.
- Defining separate address pools for each subnet.
- Configuring default gateway and DNS options.
- Using reservations for infrastructure devices.
- Monitoring DHCP leases and address allocation.
- Documenting DHCP-related security considerations.

Any future DHCP service would need to be tested independently on the intended internal networks.

## 11. Related Documentation

- [Stage 1 Overview](README.md)
- [Network Addressing](network-addressing.md)
- [IP Routing](routing.md)
- [Historical project architecture](../../../original-project.md)
- [DHCP Investigation Lab Record](../../labs/stage-01-networking/04-dhcp-investigation.md)