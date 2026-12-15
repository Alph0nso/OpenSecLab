# Lab 1: Plan the First VLAN Path

**Status: proposed exercise; not built or validated.** This is the first hands-on network proof. We will create fresh VMs and leave the existing registered VMs untouched.

## Goal

Carry one endpoint's VLAN 10 traffic through an access switch and CORE-DIST to OPNsense, then test that the endpoint reaches its gateway. This small path checks the VirtualBox and Open vSwitch behavior before we expand the design.

## Proposed VMs

1. OPNsense firewall
2. CORE-DIST switch running Linux/Open vSwitch
3. ACCESS-USER switch running Linux/Open vSwitch
4. Minimal Linux endpoint

## Simulated cable map

| Cable | VirtualBox Internal Network name | Endpoint A | Endpoint B |
|---|---|---|---|
| Firewall to core | `LAB-PROOF-OPN-CORE` | OPNsense Adapter 2 | CORE-DIST Adapter 1 |
| Core to access | `LAB-PROOF-CORE-ACCESS` | CORE-DIST Adapter 2 | ACCESS-USER Adapter 1 |
| Access to endpoint | `LAB-PROOF-ACCESS-ENDPOINT` | ACCESS-USER Adapter 2 | Linux endpoint Adapter 1 |

OPNsense Adapter 1 will use per-VM NAT for its WAN connection. No other adapter is assigned to NAT in this proof. Every Internal Network name represents a single cable and should have exactly two attached VM adapters.

## VLAN behavior to learn

- VLAN 10 is carried tagged on the OPNsense-to-core and core-to-access trunks.
- The access switch endpoint port presents VLAN 10 as untagged Ethernet to the Linux endpoint.
- OPNsense has a VLAN 10 interface on its trunk and will be the endpoint's proposed gateway, `10.60.10.1`.
- The endpoint's candidate address is `10.60.10.100/24`; configure this only after confirming the VLAN path and gateway plan.
- Open vSwitch forwards frames between its separate VirtualBox adapter segments. If two VMs attach directly to the same Internal Network, they bypass the switch VM and that does not prove OVS switching.

Switch adapter Promiscuous Mode must be set to **Allow All** where needed for OVS to receive frames addressed to downstream devices. We will record and test the exact setting on this VirtualBox build.

## Success checks

1. Each virtual cable has only its two intended adapter endpoints.
2. The Linux endpoint sends and receives frames through ACCESS-USER and CORE-DIST.
3. VLAN 10 reaches the OPNsense VLAN interface, and the endpoint can reach the gateway.
4. An unrelated VLAN or prohibited path cannot reach the endpoint.
5. We record actual commands, output, and any fixes. Do not mark success based only on the diagram or VM power state.

## Before creating VMs

Choose the Linux distribution for the switch VMs and endpoint, then confirm its installer ISO is available. Recheck host RAM before assigning VM memory. The architecture's 256 MB per switch allocation is a starting estimate that must be tested with the selected operating system and OVS package.
