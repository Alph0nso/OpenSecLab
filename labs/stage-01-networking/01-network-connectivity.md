\# Lab 01 — ICMP Network Connectivity



\## 1. Objective



Investigate communication between two Ubuntu virtual machines using ICMP and observe how network packets travel across the isolated virtual LAN.



\## 2. Environment



| Component | Configuration |

|---|---|

| Virtualization | Oracle VirtualBox |

| Network | LAB-LAN |

| Subnet | `192.168.10.0/24` |

| Ubuntu Server | `192.168.10.1` |

| Ubuntu Client | `192.168.10.10` |

| Protocol | ICMP |



\## 3. Experiment



The Ubuntu Client was used to test connectivity with the Ubuntu Server.



The `ping` utility was used to send ICMP Echo Requests to the server.



Example command:



```bash

ping 192.168.10.1

```



Packet traffic was observed on the server's internal network interface using:



```bash

sudo tcpdump -i enp0s8 -nn icmp

```



\## 4. Observations



\- Communication between the two virtual machines was successful.

\- ICMP Echo Request packets were observed.

\- Corresponding ICMP Echo Reply packets were observed.

\- The traffic was visible on the server's `enp0s8` interface.



\## 5. Technical explanation



ICMP (Internet Control Message Protocol) is used by network devices to exchange control and diagnostic messages.



The `ping` utility commonly uses two ICMP message types:



\- \*\*Echo Request:\*\* asks another device to respond.

\- \*\*Echo Reply:\*\* indicates that the receiving device responded.



Successful communication demonstrates that the two machines can exchange IP packets across the internal network.



\## 6. Conclusion



The experiment confirmed basic IP connectivity between the Ubuntu Server and Ubuntu Client.



It also demonstrated how `tcpdump` can be used to observe ICMP traffic directly from a network interface.



\## 7. Learning outcomes



\- Understood the purpose of ICMP.

\- Learned how `ping` tests network reachability.

\- Observed Echo Request and Echo Reply packets.

\- Used `tcpdump` for basic packet analysis.



\---



\*This report documents an experiment conducted in the OpenSecLab virtual network environment.\*

