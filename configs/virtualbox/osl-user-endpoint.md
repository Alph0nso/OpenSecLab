# As-built: `OSL-USER-ENDPOINT`

- **Status:** Ubuntu endpoint installed; DHCP and a temporary untagged ping to OPNsense succeeded according to the user. VLAN 10 static addressing is not configured.
- **Role:** Linux client endpoint for the Stage 1 connectivity path.
- **Hostname/account:** `osl-user-endpoint` / `userendpoint`.
- **Resources:** Not yet recorded.
- **VirtualBox Adapter 1:** Promiscuous Mode **Deny** (user-confirmed); intended Internal Network is `LAB-PROOF-ACCESS-ENDPOINT`. Confirm the actual attachment name and Cable Connected status when reviewing the VM settings.
- **Guest interface:** `enp0s8` currently shows DHCP address `192.168.1.168/24` and a DHCP default route via `192.168.1.1`. The mapping from this Linux interface to a VirtualBox adapter has not yet been matched by MAC address.
- **Temporary baseline:** User reports `ping -c 3 192.168.1.1` succeeds with the temporary untagged LAN. The planned VLAN 10 address is `10.60.10.100/24` with gateway `10.60.10.1`; neither has been configured.

No password, private key, VM storage path, or full VirtualBox export is recorded here. Replace the temporary untagged configuration with the VLAN 10 plan only after the VLAN trunk and gateway are configured.
