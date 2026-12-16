# As-built: `OSL-CORE-DIST`

- **Status:** Guest OS, switch package, and initial Layer 2 bridge configured; VLAN behavior and end-to-end forwarding remain unvalidated.
- **Role:** Core/distribution Open vSwitch node for the Stage 1 proof.
- **VirtualBox version:** 7.2.22
- **Guest:** Ubuntu Server 26.04.1
- **Resources:** 1 vCPU, 1.5 GB RAM during installation, 8 GB dynamically allocated disk (VM settings confirmed by the user).
- **VirtualBox Adapter 1:** NAT, enabled; temporary setup and SSH access only.
- **VirtualBox Adapter 2:** Internal Network `LAB-PROOF-CORE-ACCESS`, cable connected, Promiscuous Mode **Allow All**; currently paired with ACCESS-USER Adapter 2. This is an interim adapter assignment while ACCESS-USER Adapter 1 remains NAT.
- **VirtualBox Adapter 3:** Internal Network `LAB-PROOF-OPN-CORE`, cable connected, Promiscuous Mode **Allow All**; paired with OPNsense Adapter 2.
- **Guest interface map:** VirtualBox Adapter 1 maps to `enp0s3`, Adapter 2 to `enp0s8`, and Adapter 3 to `enp0s9`, confirmed by matching adapter MAC addresses. The virtual MACs are omitted from this public record.
- **Open vSwitch:** `openvswitch-switch` package installed; service reported active; `ovs-vsctl show` reports version 3.7.1. Bridge `br0` contains `enp0s8` (CORE-ACCESS link) and `enp0s9` (OPN-CORE link); `enp0s3` remains outside the bridge for temporary NAT management. The bridge is currently untagged/default VLAN behavior; VLAN 10 and forwarding tests are still pending.
- **Temporary SSH access:** Windows loopback `127.0.0.1:2222` forwards to guest TCP port 22; login account `coredist`. SSH login and host-key verification succeeded.

No password, private key, host-specific VM path, or full VirtualBox export is stored here. This record reflects the state confirmed by `ovs-vsctl show`; update it after VLAN configuration, adding adapters, or changing the temporary management path.
