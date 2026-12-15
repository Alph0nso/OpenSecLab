# Lab 1: Plan the First VLAN Path

**Status: installer verified; network exercise not built or validated.** On 2026-12-15, the SHA-256 reported for `ubuntu-26.04.1-live-server-amd64.iso` matched Ubuntu's published checksum. Ubuntu's download page lists 1.5 GB as the minimum system memory for ISO installation, so the Ubuntu VMs need that allocation while they are being installed. We will create fresh VMs and leave the existing registered VMs untouched.

Ubuntu publishes this file as the amd64 Ubuntu Server 26.04.1 LTS image. Its published SHA-256 value is `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` in the [official checksum list](https://releases.ubuntu.com/26.04/SHA256SUMS). The check matched; the local file path is omitted from this public record.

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

## Memory plan

Install Linux VMs one at a time with 1.5 GB assigned. After each install, test the idle server and Open vSwitch services at 512 MB; try 256 MB only if the service remains stable and forwarding tests pass. The 256 MB value is a possible post-install runtime target, not an Ubuntu installer requirement. Recheck host RAM before powering on OPNsense and all three Linux VMs together. [Ubuntu Server download and requirements](https://ubuntu.com/download/server).

## Before creating VMs

The ISO checksum is verified. If the ISO is downloaded again or replaced, repeat the check before using the new copy.

In PowerShell, after replacing the path with the ISO's actual location, run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\ubuntu-26.04.1-live-server-amd64.iso'
```

Compare the `Hash` value with the published value above. If they differ, do not use that file; download a fresh copy from Ubuntu and verify again.
