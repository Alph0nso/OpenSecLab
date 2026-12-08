\# Lab 02 — ARP Investigation



\## 1. Objective



Investigate how devices on a local IPv4 network discover the MAC addresses associated with other devices' IP addresses.



\## 2. Environment



| Component | Configuration |

|---|---|

| Virtualization | Oracle VirtualBox |

| Network | LAB-LAN |

| Subnet | `192.168.10.0/24` |

| Ubuntu Server | `192.168.10.1` |

| Ubuntu Client | `192.168.10.10` |

| Protocol | ARP |



\## 3. Background



ARP (Address Resolution Protocol) is used in IPv4 Ethernet networks to discover the MAC address associated with an IPv4 address on the local network.



For example, the Ubuntu Client needs the server's MAC address before it can send an Ethernet frame directly to the server.



\## 4. Experiment



The Ubuntu Client communicated with the Ubuntu Server using its internal network address.



The ARP neighbour table can be inspected using:



```bash

ip neigh show

```



ARP traffic can be observed on the server using:



```bash

sudo tcpdump -i enp0s8 -nn -e arp

```



\## 5. Observations



During previous experiments, ARP requests were observed on the internal network.



The capture showed a device asking which Ethernet address was associated with an IPv4 address.



The ARP exchange helps devices build and update their neighbour tables.



\## 6. Technical explanation



ARP works between the network and data-link layers in the traditional networking model.



The basic process is:



1\. A device checks its ARP neighbour table.

2\. If the destination's MAC address is unknown, it broadcasts an ARP request.

3\. The device owning the requested IPv4 address responds with its MAC address.

4\. The sender can then address Ethernet frames to that MAC address.



ARP requests are broadcast on the local Layer 2 network, while ARP replies are commonly unicast.



\## 7. Conclusion



The experiment demonstrated how IPv4 devices discover Ethernet addresses needed for local network communication.



ARP is an important part of understanding Ethernet communication, switching, and local network troubleshooting.



\## 8. Learning outcomes



\- Understood the purpose of ARP.

\- Learned the relationship between IPv4 addresses and MAC addresses.

\- Learned how to inspect the neighbour table.

\- Observed ARP traffic using `tcpdump`.



\---



\*This report documents observations from the OpenSecLab virtual network environment.\*

