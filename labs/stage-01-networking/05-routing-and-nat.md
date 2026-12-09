\# Lab 05 — Inter-Subnet Routing and NAT



\## 1. Objective



Configure an Ubuntu Server virtual machine to act as a router between two isolated virtual networks.



Investigate inter-subnet communication, IPv4 forwarding, Network Address Translation (NAT), DNS configuration, and internet connectivity from both networks.



\## 2. Environment



| Component | Configuration |

|---|---|

| Virtualization | Oracle VirtualBox |

| Router | Ubuntu-Lab |

| Router NAT interface | `enp0s3` — `10.0.2.15/24` |

| Router LAB-LAN interface | `enp0s8` — `192.168.10.1/24` |

| Router LAB-DEV interface | `enp0s9` — `192.168.20.1/24` |

| LAB-LAN subnet | `192.168.10.0/24` |

| LAB-DEV subnet | `192.168.20.0/24` |

| Client 1 | `192.168.10.10/24` |

| Client 2 | `192.168.20.10/24` |

| DNS server | `1.1.1.1` |



\## 3. Experiment



\### 3.1 Network configuration



Two separate internal networks were created in VirtualBox:



\- LAB-LAN: `192.168.10.0/24`

\- LAB-DEV: `192.168.20.0/24`



Ubuntu-Lab was configured with an interface connected to each network.



Each client received a static IP address and a default gateway pointing to its respective router interface.



Client 1:

\- IP: `192.168.10.10/24`

\- Gateway: `192.168.10.1`



Client 2:

\- IP: `192.168.20.10/24`

\- Gateway: `192.168.20.1`



Netplan was used to configure the static addresses, default routes, and DNS servers.



\### 3.2 IPv4 forwarding



IPv4 forwarding was enabled on Ubuntu-Lab:



```bash

sudo sysctl -w net.ipv4.ip\_forward=1

```



The setting was made persistent using:



```text

/etc/sysctl.d/99-openseclab-router.conf

```



Configuration:



```ini

net.ipv4.ip\_forward=1

```



The configuration was applied using:



```bash

sudo sysctl --system

```



\### 3.3 Network Address Translation



A NAT masquerading rule was added to the router:



```bash

sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE

```



This allows traffic from the internal networks to use the router's external interface when accessing the internet.



The `iptables-persistent` package was installed to preserve firewall rules across reboots.



The rules were saved using:



```bash

sudo netfilter-persistent save

```



The saved configuration was verified in:



```text

/etc/iptables/rules.v4

```



\### 3.4 Connectivity testing



Internet connectivity was tested from both clients using:



```bash

ping -c 4 8.8.8.8

```



DNS resolution and connectivity were tested using:



```bash

ping -c 4 google.com

```



Inter-subnet communication was tested from Client 1 to Client 2:



```bash

ping -c 4 192.168.20.10

```



\### 3.5 SSH jump-host access



SSH access to both clients was tested from the Windows host through Ubuntu-Lab.



Client 1:



```powershell

ssh -J ubuntu@127.0.0.1:2222 ubuntu2@192.168.10.10

```



Client 2:



```powershell

ssh -J ubuntu@127.0.0.1:2222 ubuntu2@192.168.20.10

```



This uses Ubuntu-Lab as an SSH jump host to reach machines on the internal networks.



\## 4. Observations



\- Both internal networks were configured with separate subnets.

\- Ubuntu-Lab successfully routed traffic between the two networks.

\- IPv4 forwarding remained enabled after reboot.

\- The NAT masquerading rule was restored after reboot.

\- Client 1 successfully reached `8.8.8.8` with 0% packet loss.

\- Client 2 successfully reached `8.8.8.8` with 0% packet loss.

\- Both clients successfully resolved and reached `google.com`.

\- Client 1 successfully communicated with Client 2 across the two subnets.

\- SSH access from Windows to both clients through Ubuntu-Lab was successful.



\## 5. Technical explanation



\### IPv4 forwarding



A router forwards IP packets between different networks.



Linux systems normally do not forward IPv4 packets between interfaces unless IP forwarding is enabled.



The setting:



```text

net.ipv4.ip\_forward = 1

```



allows Ubuntu-Lab to perform this function.



\### Default gateway



A default gateway is the next-hop router used when a destination is outside the local subnet.



Client 1 uses `192.168.10.1`, while Client 2 uses `192.168.20.1`.



\### Network Address Translation



NAT modifies packet addressing as traffic leaves the internal network.



Masquerading is a form of source NAT that uses the outgoing interface's current IP address.



This allows both internal networks to access external networks through Ubuntu-Lab.



\### SSH jump host



An SSH jump host provides an intermediate connection point to reach another machine.



In this experiment, Ubuntu-Lab provides SSH access to both internal clients without requiring direct external access to their SSH services.



\## 6. Conclusion



The experiment successfully demonstrated how an Ubuntu Server can operate as a router between two isolated virtual networks.



IPv4 forwarding and NAT enabled inter-subnet communication and internet access from both client networks.



Persistent configuration was also implemented and verified for the router's forwarding and NAT settings after reboot.



\## 7. Learning outcomes



\- Learned how routers forward packets between different subnets.

\- Configured static IP addresses and default gateways using Netplan.

\- Enabled persistent IPv4 forwarding.

\- Configured NAT masquerading using iptables.

\- Used iptables-persistent to preserve NAT rules across reboots.

\- Tested internet connectivity and DNS resolution.

\- Established SSH connections through a jump host.

\- Understood how multiple virtual networks can communicate through a Linux router.



\---



\*This report documents an experiment conducted in the OpenSecLab virtual network environment.\*

