# Validation Record: OPNsense Install and Interface Readiness

- **Date/time:** 2026-12-16 (time not recorded)
- **Lab/stage:** Stage 1, firewall VM preparation
- **Status:** Pass
- **Design or config revision:** Stage 1 proposed VLAN path; no OVS bridge or VLAN path tested
- **VirtualBox version:** 7.2.22
- **VMs and guest versions:** `OSL-OPNSENSE`, OPNsense 26.7 amd64

## Test setup

- **Source:** OPNsense local console
- **Destination:** VirtualBox NAT WAN and isolated internal LAN attachment
- **Protocol/service:** DHCPv4/DHCPv6 on WAN; local interface assignment
- **Command or procedure:** Boot installed VM and inspect console interface summary.

## Expected result

WAN maps to Adapter 1 (NAT) and receives DHCP settings. LAN maps to Adapter 2 (`LAB-PROOF-OPN-CORE`).

## Observed result

Console reports WAN `le0` with DHCPv4 `10.0.2.15/24` and DHCPv6, and LAN `le1` with `192.168.1.1/24`. VirtualBox config confirms Adapter 1 is NAT and Adapter 2 is on `LAB-PROOF-OPN-CORE`; CORE-DIST Adapter 3 is attached to the same Internal Network with Promiscuous Mode Allow All.

## Evidence

- **Evidence path(s):** Console status supplied by the user; relevant VirtualBox adapter settings checked with read-only `VBoxManage` output.
- **Sanitization performed:** Omitted MAC addresses, credentials, and VM storage paths.

## Troubleshooting and learning notes

- **What failed or surprised you:** Initial boot reported that the CPU did not support long mode.
- **Cause:** VirtualBox VM profile was `Other/Unknown` with PAE off, rather than FreeBSD (64-bit). The VM was changed to the 64-bit FreeBSD profile before installation completed.
- **Fix or next action:** OPNsense now boots with assigned WAN/LAN interfaces. Configure the core OVS bridge next; then add VLAN 10. No end-to-end traffic has passed yet.
- **Concept learned:** A DHCP lease on the firewall WAN confirms the NAT uplink only. It does not prove the LAN trunk, VLAN, or OVS data path.
