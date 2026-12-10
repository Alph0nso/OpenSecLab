# OpenSecLab

**A hands-on networking and cybersecurity home lab.**

OpenSecLab is a practical learning project focused on understanding computer networks, building isolated lab environments, exploring network protocols, and developing cybersecurity skills through documented experiments.

Rather than simply following tutorials, this project aims to understand how each component works, observe its behaviour, and document the findings.

## Project objectives

- Build and understand a virtual network environment.
- Study networking fundamentals and common protocols.
- Capture and analyze network traffic.
- Learn security monitoring and log analysis.
- Develop scripting and automation skills.
- Document practical experiments and technical findings.

## Lab environment

| Component | Details |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Router VM | Ubuntu Server 26.04.1 LTS (Ubuntu-Lab) |
| Client VM | Ubuntu Server 26.04.1 LTS |
| Networking | NAT + Internal Network |
| Internal networks | `LAB-LAN` (`192.168.10.0/24`), `LAB-DEV` (`192.168.20.0/24`) |

### Network architecture

The current lab uses Ubuntu-Lab as a router between two isolated VirtualBox Internal Networks. Clients use static IPv4 addressing on each subnet.

- **Ubuntu-Lab external interface:** `enp0s3` — VirtualBox NAT (`10.0.2.15`)
- **Ubuntu-Lab LAB-LAN interface:** `enp0s8` — `192.168.10.1/24`
- **Ubuntu-Lab LAB-DEV interface:** `enp0s9` — `192.168.20.1/24`
- **Ubuntu Client 1:** `192.168.10.10/24`, gateway `192.168.10.1`
- **Ubuntu Client 2:** `192.168.20.10/24`, gateway `192.168.20.1`
- **Forwarding policy:** default-deny; inter-subnet forwarding is blocked, while outbound internet access is allowed through NAT.
- **Client DNS:** clients are configured to query `1.1.1.1` directly.

IPv4 forwarding, NAT, and firewall rules were verified to persist after reboot. DNS packet capture confirmed a client query and response with `1.1.1.1` on the LAB-LAN interface. Internal DHCP, internal DNS, IPv6 forwarding, VLANs, and a management network are not part of Stage 1; DHCP is a possible future extension.

## Project roadmap

| Stage | Focus | Status |
|---|---|---|
| 01 | Networking fundamentals and infrastructure | Complete |
| 02 | Security monitoring and log analysis | Planned |
| 03 | Scripting and automation | Planned |
| 04 | Security integration and investigations | Planned |

## Stage 01 - Networking fundamentals

Experiments and topics include:

- Network interfaces and IP addressing
- Ethernet and MAC addresses
- LAN switching concepts
- ARP and ICMP
- TCP and SSH
- DNS resolution
- DHCP investigation (VirtualBox NAT); internal clients use static addressing
- Routing and subnetting
- Packet capture and analysis
- Network troubleshooting

Each completed experiment will be documented with its objective, setup, observations, explanation, and conclusions.

## Repository structure

```text
OpenSecLab/
|-- README.md
|-- .gitignore
|-- configs/
|-- diagrams/
|-- docs/
|   |-- architecture/
|   |-- fundamentals/
|-- labs/
|   |-- stage-01-networking/
|   |-- stage-02-security-monitoring/
|   |-- stage-03-automation/
|   |-- stage-04-security-integration/
|-- screenshots/
|-- scripts/
```

## Documentation principles

Every experiment should explain:

1. What is being investigated?
2. Why does it matter?
3. How was the lab configured?
4. What was observed?
5. What do the results mean?
6. What did the experiment teach?

## Project philosophy

The goal is not just to make things work. It is to understand why they work.

This is an evolving educational project. Its documentation and capabilities will grow as new stages are completed.

**All experiments are conducted in my own lab environment or on systems for which I have authorization.**
