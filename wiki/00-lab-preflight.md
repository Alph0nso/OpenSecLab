# Lab 0: Host and Address Preflight

**Status: checked on 2026-12-13.** This is a read-only preparation lab. No VMs or network settings were changed.

## Goal

Before creating virtual networks, learn which networks already exist on the host and avoid choosing a lab range that conflicts with them.

## Concepts

- A **host-only network** connects the host and attached VMs; it is separate from the home router's network.
- A **per-VM NAT adapter** gives a VM outbound connectivity through VirtualBox NAT. A **NAT Network** is a separately configured shared VirtualBox network object. Listing no NAT Networks does not mean per-VM NAT adapters are unavailable.
- An **Internal Network** is a private virtual Ethernet segment shared by VMs attached to the same exact network name. In this project, each segment will represent one simulated cable.
- Private address ranges still need to be unique across the host LAN, VPN routes, VirtualBox networks, and any future cloud network.

## Checks and observations

- VirtualBox is installed at `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe`, version `7.2.22r175245`. It is not on the current shell PATH.
- The host's current Wi-Fi range and the proposed `10.60.0.0/16` lab block do not overlap. The exact home-network address is omitted from this public project record.
- The current IPv4 route table showed no `10.x.x.x` routes. Recheck if a VPN or new network is connected later.
- One VirtualBox host-only adapter exists with an automatically assigned `169.254.0.0/16` link-local address and DHCP disabled. It does not overlap the proposed lab range. It is not needed for the initial Internal Network switch proof.
- No separately configured VirtualBox NAT Networks were listed. A VM can still use the built-in per-adapter NAT mode for WAN access.
- Earlier project VMs are still registered in VirtualBox. They were left unchanged; the new lab will use fresh VM names and will not depend on the old LAB-LAN/LAB-DEV setup.

## What this tells us

The proposed `10.60.0.0/16` block is clear against the host networks and routes observed during this check. Keep it as a candidate, and repeat the route check whenever connecting a VPN or cloud environment that might add routes.

The host can use VirtualBox 7.2.22. The first network exercise should use **Internal Network** segments between fresh VMs. Use a per-VM NAT adapter only for the firewall's WAN side when we reach that step; do not attach endpoints directly to NAT if the goal is to observe their routed path through OPNsense.

## Next lab

Draw the first four-VM path before creating VMs:

`Linux endpoint — access switch — CORE-DIST — OPNsense — NAT/Internet`

<<<<<<< HEAD
Each dash is a separate two-ended VirtualBox Internal Network cable except the OPNsense WAN, which uses per-VM NAT. The proposed Internal Network names are `LAB-PROOF-OPN-CORE`, `LAB-PROOF-CORE-ACCESS`, and `LAB-PROOF-ACCESS-ENDPOINT`. Each name represents one cable with exactly two attached adapters.
=======
Each dash is a separate two-ended VirtualBox Internal Network cable except the OPNsense WAN, which uses per-VM NAT. The next step is to define the names of those three internal cable segments and identify which adapter number on each VM will connect to each end.
>>>>>>> 6c660865e55a9a0d38328da9d029a81db12ac4c4

## Recheck commands

In PowerShell, these commands show the VirtualBox version and current host routes:

```powershell
& 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe' --version
route print -4
```

Read the route table for ranges that could overlap with the lab before adding a VPN or cloud network. Do not publish the host's full route table in this repository; record only whether a conflict exists.
