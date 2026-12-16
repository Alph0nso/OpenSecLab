# Validation Record: Open vSwitch Software Readiness

- **Date/time:** 2026-12-16 (time not recorded)
- **Lab/stage:** Stage 1, switch VM preparation
- **Status:** Pass
- **Design or config revision:** Stage 1 proposed topology; no lab cables or bridges configured yet
- **VirtualBox version:** 7.2.22
- **VMs and guest versions:** `OSL-CORE-DIST` and `OSL-ACCESS-USER`, Ubuntu Server 26.04.1

## Test setup

- **Source:** Local VM consoles and read-only VirtualBox VM configuration
- **Destination:** Local Open vSwitch services in each switch VM
- **Protocol/service:** systemd service state and `ovs-vsctl` control interface
- **Command or procedure:** Install `openvswitch-switch`; run `systemctl is-active openvswitch-switch`, `ovs-vsctl show`, and `ip -o link show`; compare each guest interface MAC with its VirtualBox Adapter 1 MAC.

## Expected result

Both switch VMs report the Open vSwitch service active, show the installed version, and expose a guest interface that maps to VirtualBox Adapter 1. No bridge is expected before lab links are configured.

## Observed result

Both VMs reported the Open vSwitch service active and version `3.7.1`. Both `ovs-vsctl show` outputs showed the OVS database UUID and version with no bridges. In both VMs, Linux interface `enp0s3` MAC matched VirtualBox Adapter 1. The SSH service on ACCESS-USER reported active. After this readiness check, VirtualBox Adapter 2 on each VM was attached to `LAB-PROOF-CORE-ACCESS` with Promiscuous Mode **Allow All**; no OVS bridge was created and no traffic-forwarding behavior was tested.

## Evidence

- **Evidence path(s):** CORE-DIST and ACCESS-USER command output supplied in the project conversation; VirtualBox Adapter 1 MACs checked with read-only `VBoxManage showvminfo`.
- **Sanitization performed:** Omitted virtual MAC addresses, credentials, and host VM storage paths.

## Troubleshooting and learning notes

- **What failed or surprised you:** `systemctl` without `sudo` tried Polkit authentication and timed out.
- **Cause:** Service management was invoked without the intended `sudo` privilege escalation.
- **Fix or next action:** Run administrative service commands with `sudo`. Configure bridges and cables later; this readiness check does not prove L2 switching or VLAN behavior.
- **Concept learned:** An active OVS service confirms the switch software is available; a bridge and connected ports are still required before the VM forwards frames.
