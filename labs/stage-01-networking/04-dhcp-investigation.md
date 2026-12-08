
# DHCP Investigation

## 1. Objective

Understand how a DHCP client obtains network configuration automatically and investigate DHCP traffic using packet capture.

## 2. Lab Environment

| Component | Details |
|---|---|
| Host | Windows 11 |
| Virtualization | VirtualBox |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Network Interface | enp0s3 |
| Network Mode | VirtualBox NAT |
| Assigned IPv4 | 10.0.2.15/24 |
| Default Gateway | 10.0.2.2 |

## 3. Tools Used

- tcpdump
- networkctl
- ip
- systemd-networkd

## 4. Commands Used

```bash
ip -br addr
ip route
networkctl status enp0s3
sudo ls -lah /run/systemd/netif/leases/
sudo cat /run/systemd/netif/leases/2
sudo tcpdump -i enp0s3 -nn -e 'udp port 67 or udp port 68'
```

## 5. Observations

- The Server received IPv4 address 10.0.2.15/24 on enp0s3.
- The default gateway was 10.0.2.2.
- systemd-networkd managed the network interface.
- A DHCP lease file was present under /run/systemd/netif/leases/.
- DHCP traffic was observed using tcpdump on UDP ports 67 and 68.
- The capture showed traffic between the DHCP client and DHCP service.

## 6. Technical Findings

DHCP (Dynamic Host Configuration Protocol) automatically provides network configuration to clients.

Important DHCP message types:

- DHCP Discover
- DHCP Offer
- DHCP Request
- DHCP Acknowledgement (ACK)

These messages are commonly known as the DORA process.

DHCP normally uses:
- UDP port 67 for the server.
- UDP port 68 for the client.

## 7. Conclusion

The experiment demonstrated automatic IPv4 network configuration in the VirtualBox NAT environment and provided an opportunity to observe DHCP traffic through packet capture.
