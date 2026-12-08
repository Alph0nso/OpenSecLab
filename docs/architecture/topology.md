\# OpenSecLab Network Architecture



\## 1. Overview



OpenSecLab uses an isolated virtual network environment built with Oracle VirtualBox.



The lab currently contains two Ubuntu virtual machines:



\- Ubuntu Server (`ubuntuvm`)

\- Ubuntu Client



The environment is designed to allow network communication and packet analysis while keeping the lab network separate from the host's normal network.



\## 2. Network topology



\### Virtual machines



| Machine | Interface | Network | IP address |

|---|---|---|---|

| Ubuntu Server | enp0s3 | NAT | 10.0.2.15 |

| Ubuntu Server | enp0s8 | LAB-LAN | 192.168.10.1 |

| Ubuntu Client | Internal adapter | LAB-LAN | 192.168.10.10 |



\### Network diagram



```text

&#x20;                 Internet

&#x20;                    |

&#x20;             VirtualBox NAT

&#x20;                    |

&#x20;               enp0s3

&#x20;             10.0.2.15

&#x20;                    |

&#x20;             Ubuntu Server

&#x20;               ubuntuvm

&#x20;                    |

&#x20;               enp0s8

&#x20;             192.168.10.1

&#x20;                    |

&#x20;         VirtualBox Internal Network

&#x20;                 LAB-LAN

&#x20;                    |

&#x20;             Ubuntu Client

&#x20;             192.168.10.10

```



\## 3. Network components



\### NAT adapter



The server's NAT adapter provides external network connectivity through VirtualBox.



It allows the Ubuntu Server VM to access external resources without exposing the internal lab network directly to the physical network.



\### Internal Network



The `LAB-LAN` adapter connects the Ubuntu Server and Ubuntu Client through an isolated virtual network.



Its subnet is:



`192.168.10.0/24`



The server uses `192.168.10.1`, while the client uses `192.168.10.10`.



\### Why two adapters?



The two adapters serve different purposes:



\- NAT provides external connectivity.

\- Internal Network provides communication between lab machines.



This separation makes it possible to experiment with networking concepts in a controlled environment.



\## 4. Current capabilities



The lab has been used to investigate:



\- IP addressing and network interfaces

\- ICMP communication

\- ARP behaviour

\- TCP connections and SSH

\- DNS resolution

\- DHCP activity

\- Packet capture using tcpdump



\## 5. Future development



Planned improvements include:



\- More detailed network topology documentation

\- LAN switching and subnetting experiments

\- Firewall configuration

\- Security monitoring

\- Automated network investigations



\---



\*OpenSecLab is an evolving educational project. This document will be updated as the lab architecture develops.\*

