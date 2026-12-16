# As-built: `OSL-CORE-DIST`

- **Status:** Guest OS and switch package installed; no lab bridge or VLAN configured yet.
- **Role:** Core/distribution Open vSwitch node for the Stage 1 proof.
- **VirtualBox version:** 7.2.22
- **Guest:** Ubuntu Server 26.04.1
- **Resources:** 1 vCPU, 1.5 GB RAM during installation, 8 GB dynamically allocated disk (VM settings confirmed by the user).
- **VirtualBox Adapter 1:** NAT, enabled; temporary setup and SSH access only.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-CORE-ACCESS`, cable connected, Promiscuous Mode **Allow All**; currently paired with ACCESS-USER Adapter 2. This is an interim adapter assignment while ACCESS-USER Adapter 1 remains NAT.
- **Guest interface map:** VirtualBox Adapter 1 maps to Linux `enp0s3`, confirmed by matching the adapter MAC addresses. The virtual MAC is omitted from this public record.
- **Open vSwitch:** `openvswitch-switch` package installed; service reported active; `ovs-vsctl show` reports version 3.7.1. No bridge exists yet.
- **Temporary SSH access:** Windows loopback `127.0.0.1:2222` forwards to guest TCP port 22; login account `coredist`. SSH login and host-key verification succeeded.

No password, private key, host-specific VM path, or full VirtualBox export is stored here. This record reflects the currently confirmed state; update it after creating bridges, adding adapters, or changing the temporary management path.
