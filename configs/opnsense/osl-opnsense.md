# As-built: `OSL-OPNSENSE`

- **Status:** Installed; VLAN 10 is assigned as LAN and its gateway is configured. Endpoint VLAN reachability and final firewall policy are not yet validated.
- **Role:** Stage 1 firewall and VLAN 10 gateway.
- **VirtualBox version:** 7.2.22
- **Guest:** OPNsense 26.7 amd64
- **Resources:** 2 vCPUs, 3120 MB RAM, 18 GB dynamically allocated VDI.
- **Firmware / OS profile:** BIOS / FreeBSD (64-bit).
- **VirtualBox Adapter 1:** NAT for WAN.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-OPN-CORE`, paired with CORE-DIST Adapter 3; Promiscuous Mode **Deny** (user-confirmed).
- **Console interface assignment:** WAN `le0`; LAN `le1_vlan10` (VLAN ID 10, parent `le1`).
- **WAN state:** DHCPv4 `10.0.2.15/24` and DHCPv6 from VirtualBox NAT, as shown on the console.
- **LAN state:** `10.60.10.1/24` on `le1_vlan10`. LAN DHCP was left disabled; the endpoint will use a static address.
- **Web administration:** HTTPS URL `https://10.60.10.1` was shown on the console; browser access has not been tested.

No password, private key, full VirtualBox export, or VM storage path is recorded here. The console status and HTTPS certificate fingerprint were observed on 2026-12-17; the fingerprint is omitted from this record.
