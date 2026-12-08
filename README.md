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
| Main lab VM | Ubuntu Server 26.04.1 LTS |
| Client VM | Ubuntu |
| Networking | NAT + Internal Network |
| Main lab network | `192.168.10.0/24` |

### Network architecture

The current lab uses two virtual machines connected through an isolated VirtualBox Internal Network.

- **Ubuntu Server:** `192.168.10.1`
- **Ubuntu Client:** `192.168.10.10`
- **Internal Network:** `LAB-LAN`
- **Internet connectivity:** VirtualBox NAT adapter on the server VM.

The server also has a NAT interface for external connectivity. The internal lab network is separate from the host's normal network.

## Project roadmap

| Stage | Focus | Status |
|---|---|---|
| 01 | Networking fundamentals and infrastructure | In progress |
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
- DHCP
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