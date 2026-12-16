# As-built: `OSL-ACCESS-USER`

- **Status:** Guest OS and switch package installed; no lab bridge or VLAN configured yet.
- **Role:** User access Open vSwitch node for the Stage 1 proof.
- **VirtualBox version:** 7.2.22
- **Guest:** Ubuntu Server 26.04.1 (`resolute` package repositories)
- **Hostname/account:** `osl-access-user` / `accessadmin`
- **Resources:** 1 vCPU, 1.5 GB RAM, 8 GB dynamically allocated VDI.
- **VirtualBox Adapter 1:** NAT, enabled; temporary setup and SSH access.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-CORE-ACCESS`, cable connected, Promiscuous Mode **Allow All**; currently paired with CORE-DIST Adapter 2. This is an interim adapter assignment; the proposed final cable map uses ACCESS-USER Adapter 1 for the CORE-DIST uplink.
- **Guest interface map:** VirtualBox Adapter 1 maps to Linux `enp0s3`, confirmed by matching adapter MAC addresses. The virtual MAC is omitted from this public record.
- **Open vSwitch:** `openvswitch-switch` version 3.7.1 installed; service reported active; `ovs-vsctl show` reports version 3.7.1. No bridge exists yet.
- **OpenSSH:** `openssh-server` installed; `ssh` service reported active.
- **Temporary SSH access:** A NAT rule is configured for TCP host `127.0.0.1:2223` to guest port 22; login account `accessadmin`. Direct login has not yet been validated. CORE-DIST can become an SSH jump host after the inter-switch path and management addressing are configured.

No password, private key, host-specific VM path, or full VirtualBox export is stored here. Update this record after creating bridges, adding adapters, or changing the temporary management path.
