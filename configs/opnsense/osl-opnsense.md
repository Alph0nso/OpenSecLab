# As-built: `OSL-OPNSENSE`

- **Status:** Installed; initial WAN/LAN assignment is configured. VLAN 10, firewall policy, and OVS forwarding are not yet configured.
- **Role:** Stage 1 firewall and VLAN 10 gateway.
- **VirtualBox version:** 7.2.22
- **Guest:** OPNsense 26.7 amd64
- **Resources:** 2 vCPUs, 3120 MB RAM, 18 GB dynamically allocated VDI.
- **Firmware / OS profile:** BIOS / FreeBSD (64-bit).
- **VirtualBox Adapter 1:** NAT for WAN.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-OPN-CORE`, paired with CORE-DIST Adapter 3; Promiscuous Mode **Deny** (user-confirmed).
- **Console interface assignment:** WAN `le0`; LAN `le1`.
- **WAN state:** DHCPv4 `10.0.2.15/24` and DHCPv6 from VirtualBox NAT, as shown on the console.
- **LAN state:** Temporary `192.168.1.1/24` on `le1`. This is on an isolated Internal Network; the planned VLAN 10 gateway `10.60.10.1` has not been configured.
- **Web administration:** Not tested; the OVS bridge is not configured.

No password, private key, full VirtualBox export, or VM storage path is recorded here. Replace the temporary LAN configuration with the planned VLAN 10 interface after OVS forwarding is ready.
