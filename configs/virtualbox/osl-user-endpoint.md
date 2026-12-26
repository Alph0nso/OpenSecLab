# As-built: `OSL-USER-ENDPOINT`

- **Status:** Ubuntu endpoint is connected to the ACCESS-USER VLAN 10 access port; temporary static addressing is configured and gateway ping is user-reported as passing. Persistent address configuration remains pending.
- **Role:** Linux client endpoint for the Stage 1 connectivity path.
- **Hostname/account:** `osl-user-endpoint` / `userendpoint`.
- **Resources:** Not yet recorded.
- **VirtualBox Adapter 1:** Disabled (`nic1=none`). The user had set its Promiscuous Mode to **Deny**; this adapter is not part of the active data path.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-ACCESS-ENDPOINT`, cable connected; paired with ACCESS-USER Adapter 3. Its MAC was matched to guest interface `enp0s8`. Promiscuous Mode for this active adapter was not included in the machine-readable settings output.
- **Guest interface:** `enp0s8` previously received DHCP address `192.168.1.168/24` and a DHCP default route via `192.168.1.1` on the temporary untagged LAN. That old address is not the current VLAN 10 configuration and may remain stale in the guest until replaced.
- **VLAN 10 runtime state:** The ACCESS-USER port connected to this endpoint is configured as access VLAN 10. Temporary address `10.60.10.100/24` and default gateway `10.60.10.1` were set with `ip` commands. The user reports `ping -c 4 10.60.10.1` completed with 0% packet loss; exact output and RTT were not captured. These `ip` settings do not persist across reboot.

No password, private key, VM storage path, or full VirtualBox export is recorded here. The VLAN trunk, OPNsense gateway, and temporary endpoint address have been configured. Make the endpoint address persistent, then test Internet access and policy restrictions.
