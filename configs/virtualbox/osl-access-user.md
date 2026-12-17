# As-built: `OSL-ACCESS-USER`

- **Status:** Guest OS, switch package, and Layer 2 bridge ports configured; endpoint attachment, VLAN behavior, and end-to-end forwarding remain unvalidated.
- **Role:** User access Open vSwitch node for the Stage 1 proof.
- **VirtualBox version:** 7.2.22
- **Guest:** Ubuntu Server 26.04.1 (`resolute` package repositories)
- **Hostname/account:** `osl-access-user` / `accessadmin`
- **Resources:** 1 vCPU, 1.5 GB RAM, 8 GB dynamically allocated VDI.
- **VirtualBox Adapter 1:** NAT, enabled; temporary setup and SSH access.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-CORE-ACCESS`, cable connected, Promiscuous Mode **Allow All**; paired with CORE-DIST Adapter 2. Adapter 1 remains a temporary NAT management interface; keep it out of the OVS bridge.
- **VirtualBox Adapter 3:** An additional guest NIC is present and was added to the OVS bridge as the planned endpoint-facing port. Confirm in VirtualBox that it is attached to `LAB-PROOF-ACCESS-ENDPOINT` and paired with the endpoint VM's adapter before considering the cable validated.
- **Guest interface map:** VirtualBox Adapter 1 maps to Linux `enp0s3`, confirmed previously by matching MAC addresses. The current guest interface list shows `enp0s8` as its other interface, used for the internal CORE-ACCESS link; record its Adapter 2 mapping after comparing its MAC with VirtualBox. The virtual MACs are omitted from this public record.
- **Open vSwitch:** `openvswitch-switch` version 3.7.1 installed; service reported active; `ovs-vsctl show` reports version 3.7.1. Bridge `br0` contains `enp0s8` (core-facing) and `enp0s9` (planned endpoint-facing port); `enp0s3` remains outside the bridge for temporary NAT management. VLAN 10 and end-to-end forwarding tests remain pending.
- **OpenSSH:** `openssh-server` installed; `ssh` service reported active.
- **Temporary SSH access:** A NAT rule is configured for TCP host `127.0.0.1:2223` to guest port 22; login account `accessadmin`. Direct login has not yet been validated. Replace this temporary access with the designed MGMT VLAN and a dedicated PAW/jump host when that stage is built.

No password, private key, host-specific VM path, or full VirtualBox export is stored here. This record reflects the state confirmed by `ovs-vsctl show`; update it after validating the endpoint cable pairing, configuring VLANs, or changing the temporary management path.
