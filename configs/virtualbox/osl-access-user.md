# As-built: `OSL-ACCESS-USER`

- **Status:** Guest OS, switch bridge, and VLAN 10 trunk/access port settings are configured; endpoint-to-gateway forwarding remains unvalidated.
- **Role:** User access Open vSwitch node for the Stage 1 proof.
- **VirtualBox version:** 7.2.22
- **Guest:** Ubuntu Server 26.04.1 (`resolute` package repositories)
- **Hostname/account:** `osl-access-user` / `accessadmin`
- **Resources:** 1 vCPU, 1.5 GB RAM, 8 GB dynamically allocated VDI.
- **VirtualBox Adapter 1:** NAT, enabled; temporary setup and SSH access.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-CORE-ACCESS`, cable connected, Promiscuous Mode **Allow All**; paired with CORE-DIST Adapter 2. Adapter 1 remains a temporary NAT management interface; keep it out of the OVS bridge.
- **VirtualBox Adapter 3:** Internal Network `LAB-PROOF-ACCESS-ENDPOINT`, cable connected, Promiscuous Mode **Allow All**; paired with OSL-USER-ENDPOINT Adapter 2.
- **Guest interface map:** Adapter 1 maps to `enp0s3`, Adapter 2 to `enp0s8`, and Adapter 3 to `enp0s9`; all three mappings were matched to VirtualBox MAC addresses. The virtual MACs are omitted from this public record.
- **Open vSwitch:** `openvswitch-switch` version 3.7.1 installed; service reported active. Bridge `br0` contains `enp0s8` (core-facing trunk) and `enp0s9` (endpoint-facing access port); `enp0s3` remains outside the bridge for temporary NAT management. User-provided output shows `enp0s8` with `trunks: [10]` and `enp0s9` with `tag: 10`. VLAN 10 end-to-end forwarding remains unvalidated.
- **OpenSSH:** `openssh-server` installed; `ssh` service reported active.
- **Temporary SSH access:** A NAT rule is configured for TCP host `127.0.0.1:2223` to guest port 22; login account `accessadmin`. Direct login has not yet been validated. Replace this temporary access with the designed MGMT VLAN and a dedicated PAW/jump host when that stage is built.

No password, private key, host-specific VM path, or full VirtualBox export is stored here. The VLAN port settings were observed on 2026-12-17; update this record after validating endpoint forwarding or changing the temporary management path.
