# Lab 1: Plan the First VLAN Path

**Status: installer verified; network exercise not built or validated.** On 2026-12-15, the SHA-256 reported for `ubuntu-26.04.1-live-server-amd64.iso` matched Ubuntu's published checksum. Ubuntu's download page lists 1.5 GB as the minimum system memory for ISO installation, so the Ubuntu VMs need that allocation while they are being installed. We will create fresh VMs and leave the existing registered VMs untouched.

Ubuntu publishes this file as the amd64 Ubuntu Server 26.04.1 LTS image. Its published SHA-256 value is `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` in the [official checksum list](https://releases.ubuntu.com/26.04/SHA256SUMS). The check matched; the local file path is omitted from this public record.

## Goal

Carry one endpoint's VLAN 10 traffic through an access switch and CORE-DIST to OPNsense, then test that the endpoint reaches its gateway. This small path checks the VirtualBox and Open vSwitch behavior before we expand the design.

## Stage 1 task tracker

**Stage status: in progress.** Preflight is complete. `OSL-CORE-DIST` has Ubuntu Server and Open vSwitch installed, and its first adapter is mapped. `OSL-ACCESS-USER` has Ubuntu installed and is in progress. The VLAN path is not built yet. I’ll update this list as you complete each task and tell you explicitly when a checkpoint and the whole stage are done.

| # | Task | Done when | Status |
|---:|---|---|---|
| 0 | Preflight | VirtualBox version and candidate IP range checked; Ubuntu ISO checksum matches Ubuntu's published value. | **Complete** |
| 1 | Build `OSL-CORE-DIST` | Ubuntu Server is installed, Open vSwitch is installed, and we have identified which Linux interface maps to each VirtualBox adapter. | **Complete** — Open vSwitch 3.7.1 is active; VirtualBox Adapter 1 maps to Linux `enp0s3` by matching MAC addresses. SSH access is validated. See the [as-built record](../configs/virtualbox/osl-core-dist.md). |
| 2 | Build `OSL-ACCESS-USER` | Ubuntu Server and Open vSwitch are installed; its interface-to-adapter map is recorded. | **In progress** — Ubuntu, SSH, and Open vSwitch 3.7.1 are ready; Adapter 1 maps to `enp0s3`. Compare the guest MAC for `enp0s8` with VirtualBox Adapter 2 to finish recording the map. See the [as-built record](../configs/virtualbox/osl-access-user.md). |
| 3 | Connect the virtual cables | The three named Internal Networks match the cable table below; each one has exactly two VM adapters; switch adapters use the tested promiscuous-mode setting. | **In progress** — `LAB-PROOF-CORE-ACCESS` connects CORE-DIST Adapter 2 to ACCESS-USER Adapter 2; `LAB-PROOF-OPN-CORE` connects CORE-DIST Adapter 3 to OPNsense Adapter 2. Both core-facing OVS adapters use Allow All. CORE-DIST `br0` includes `enp0s8` and `enp0s9`; ACCESS-USER `br0` includes `enp0s8` and the new `enp0s9` endpoint-facing port. Both NAT management interfaces remain outside their bridges. Record the adapter setting changes and confirm the three exact VirtualBox internal-network pairings before closing this task. VLAN tagging remains pending. |
| 4 | Add OPNsense | WAN uses VirtualBox NAT; its second adapter connects to CORE-DIST; VLAN 10 gateway `10.60.10.1` is configured. | **In progress** — OPNsense 26.7 installed; WAN `le0` gets DHCP from NAT; LAN `le1` is temporarily `192.168.1.1/24`. VLAN 10 remains to be configured. See the [as-built record](../configs/opnsense/osl-opnsense.md). |
| 5 | Add the endpoint | A Linux endpoint is attached through ACCESS-USER on VLAN 10 with static address `10.60.10.100/24` and gateway `10.60.10.1`. | **In progress** — `OSL-USER-ENDPOINT` is running Ubuntu; its `enp0s8` currently has only an IPv6 link-local address, with no IPv4 address or route. Adapter mapping, DHCP, and the intended VLAN 10 configuration remain to be established. See [endpoint baseline validation](../validation/endpoint-baseline-2026-12-17.md). |
| 6 | Validate the path | VLAN tagging and OVS forwarding are demonstrated; endpoint reaches its gateway and outbound Internet through OPNsense; prohibited management/inbound access is checked. | **In progress** — The temporary untagged ping from the endpoint to OPNsense `192.168.1.1` now succeeds after VirtualBox adapter setting changes. VLAN 10, outbound Internet, and prohibited-access checks remain. See [endpoint baseline validation](../validation/endpoint-baseline-2026-12-17.md). |
| 7 | Record the result | Sanitized as-built settings and test results are saved; the topology and wiki reflect what actually worked and any known limits. | **In progress** — Interim switch and endpoint states are recorded; final as-built details and evidence depend on completing the network tests. |

I’ll call **Stage 1 complete** only after Tasks 1–7 are done, the expected and prohibited behavior has been tested, and the configuration and validation records are updated. Inter-VLAN isolation tests belong to Stage 2, when we add another zone.

## Proposed VMs

1. OPNsense firewall
2. CORE-DIST switch running Linux/Open vSwitch
3. ACCESS-USER switch running Linux/Open vSwitch
4. Minimal Linux endpoint

## Simulated cable map

Adapter 1 on each switch VM currently remains on per-VM NAT for temporary loopback-only SSH access. Keep those management interfaces out of every OVS bridge. The existing CORE-DIST-to-ACCESS-USER cable uses Adapter 2 on both VMs. The planned OPNsense and endpoint links use Adapter 3 on the relevant switch so the current management access is preserved during setup. This is a staged lab arrangement; replace the switch NAT management path with the designed MGMT VLAN and a dedicated PAW/jump host as that management stage is built. Do not use CORE-DIST as the jump host.

| Cable | VirtualBox Internal Network name | Endpoint A | Endpoint B |
|---|---|---|---|
| Firewall to core | `LAB-PROOF-OPN-CORE` | OPNsense Adapter 2 | CORE-DIST Adapter 3 |
| Core to access | `LAB-PROOF-CORE-ACCESS` | CORE-DIST Adapter 2 | ACCESS-USER Adapter 2 |
| Access to endpoint | `LAB-PROOF-ACCESS-ENDPOINT` | ACCESS-USER Adapter 3 | Linux endpoint Adapter 1 |

Correction to the proposed cable table: the actual CORE-DIST-to-ACCESS-USER link uses ACCESS-USER Adapter 2, not Adapter 1, as confirmed in VirtualBox. Every Internal Network name represents one cable and should have exactly two attached VM adapters. OPNsense Adapter 1 uses per-VM NAT for WAN; the switch VMs' NAT adapters are setup-only management links and must not be bridged into the data path.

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
4. The endpoint reaches the Internet only through OPNsense, using the configured outbound NAT and policy.
5. The endpoint cannot access the firewall's administrative interface, and no unsolicited WAN path is published to it.
6. We record actual commands, output, and any fixes. Do not mark success based only on the diagram or VM power state.

## Memory plan

Install Linux VMs one at a time with 1.5 GB assigned. After each install, test the idle server and Open vSwitch services at 512 MB; try 256 MB only if the service remains stable and forwarding tests pass. The 256 MB value is a possible post-install runtime target, not an Ubuntu installer requirement. Recheck host RAM before powering on OPNsense and all three Linux VMs together. [Ubuntu Server download and requirements](https://ubuntu.com/download/server).

## Before creating VMs

The Ubuntu ISO checksum is verified. If the ISO is downloaded again or replaced, repeat the check before using the new copy. Verify the OPNsense image separately. The loopback-only SSH forwards on switch Adapter 1 are temporary setup access; never add those NICs to OVS bridges. Replace them with the designed management VLAN and a dedicated PAW/jump host when that stage is ready.

## Build `OSL-OPNSENSE`

Download the current stable **amd64 DVD ISO** from the [official OPNsense download page](https://opnsense.org/download/) and verify it using the [official checksum/signature instructions](https://docs.opnsense.org/manual/install.html#download-and-verification). Choose the DVD image for VirtualBox's VGA console, not the serial or nano image, and do not commit the ISO to Git.

Create `OSL-OPNSENSE` with **2 vCPUs, 3 GB RAM, and a 16 GB dynamically allocated disk**. OPNsense lists 3 GB RAM as its minimum and 8 GB as the minimum recommended virtual disk size; the larger disk leaves room for updates and logs. Keep both Ubuntu switch VMs powered off during installation.

Use the BSD / FreeBSD 64-bit guest type and default BIOS boot. Configure:

| Adapter | Attachment | Purpose |
|---|---|---|
| 1 | NAT | WAN / outbound Internet |
| 2 | Internal Network `LAB-PROOF-OPN-CORE` | LAN trunk toward CORE-DIST Adapter 3 |

With the VMs powered off, add CORE-DIST Adapter 3 to the same `LAB-PROOF-OPN-CORE` Internal Network and set that OVS-facing adapter to Promiscuous Mode **Allow All**. Keep CORE-DIST Adapter 1 on its loopback-only NAT SSH access and Adapter 2 on `LAB-PROOF-CORE-ACCESS`; do not bridge Adapter 1 into OVS.

### Installer choices

1. Start `OSL-OPNSENSE` from the DVD ISO. At the live console, log in as `installer` with the published initial password `opnsense` to launch the installer. This is the installer account; create a unique root password during setup.
2. **Keymap:** accept the default unless it does not match your keyboard.
3. **Filesystem:** choose ZFS. With one virtual disk, choose the default single-disk stripe.
4. **Disk:** select the empty virtual disk that is about 16 GB. Confirm the erase prompt only after verifying it is the VM's virtual disk; this does not refer to a Windows host disk.
5. **Root password:** set a unique password and store it securely. Do not put it in this repository or send it in chat.
6. **Complete Install:** select the complete-install option and reboot when prompted. Eject the ISO from VirtualBox's virtual optical drive so the VM starts from its virtual disk.

After installation, assign interfaces at the OPNsense console if prompted. Do not create VLANs in the installer. Map the WAN interface to VirtualBox Adapter 1 (NAT) and LAN to Adapter 2 (`LAB-PROOF-OPN-CORE`). Interface names can differ; identify them using the VirtualBox adapter order and MAC addresses, then record the actual names. Allow WAN to use DHCP from VirtualBox NAT. The LAN/web-management path and VLAN 10 will be configured only after the OVS bridges are ready; for now, keep using the local console. OPNsense's live installer uses `installer` / `opnsense` by default, and its official guidance documents ZFS and the virtual-install requirements. [OPNsense virtual install guidance](https://docs.opnsense.org/manual/virtuals.html) · [Initial install guide](https://docs.opnsense.org/manual/install.html)

### First installed-boot console menu

At `Enter an option:`, first read the WAN/LAN summary printed above the menu. If WAN is the NAT adapter and has a DHCP address, and LAN is the internal adapter, leave the assignments as they are; you do not need to choose a menu option now. A typical interface display is WAN on the first NIC (often `em0`) with DHCP and LAN on the second NIC (often `em1`) with the temporary default `192.168.1.1/24`. Names and addresses can differ, so verify against adapter order/MAC rather than assuming the examples.

If the interfaces are unassigned or reversed, choose **1) Assign Interfaces**. Decline VLAN setup for now. Assign WAN to Adapter 1 (NAT), LAN to Adapter 2 (`LAB-PROOF-OPN-CORE`), leave optional interfaces blank, and confirm. If the menu later asks for IP settings, keep WAN on DHCP and leave the temporary LAN address as `192.168.1.1/24` for now. This LAN is on an isolated VirtualBox Internal Network; we will replace its temporary parent-interface configuration with the VLAN 10 gateway after the OVS path is built. Do not try the web GUI yet; the OVS bridges are not ready.

## Install `OSL-CORE-DIST`

Use these choices during the Ubuntu Server installer. Ubuntu's basic install guide recommends its defaults for a straightforward first server install. [Ubuntu Server basic installation](https://ubuntu.com/server/docs/installation/)

1. **Language and keyboard:** choose English and the keyboard layout that matches your physical keyboard.
2. **Installer update:** accept an installer update if it is offered.
3. **Install type:** choose the standard Ubuntu Server, or the minimized Server option if offered. Do not install a desktop environment; this VM's job is switching.
4. **Network:** Adapter 1 is temporarily NAT, so accept its automatic DHCP configuration. Leave proxy and mirror at their defaults.
5. **Storage:** use the entire `VBOX HARDDISK` virtual disk and the guided/default layout. This is the VM's empty 8 GB virtual disk, not the Windows host disk. Do not enable disk encryption for this learning VM.
6. **Profile:** hostname `osl-core-dist`; username `coredist` (the account created for this VM); use a unique passphrase. Never add the password to this repository or send it in chat.
7. **Ubuntu Pro:** skip for this lab.
8. **SSH:** leave OpenSSH unselected for the first install; we can enable remote administration later after the network path is ready.
9. **Featured snaps:** select none.
10. **Install and reboot:** confirm the disk changes, wait for installation to finish, reboot, and remove the ISO from VirtualBox's virtual optical drive if prompted. Log in as `coredist`.

Ubuntu Server's guide describes the default network, proxy, mirror, guided-storage, profile, SSH, and snap screens. The minimized option and exact labels may vary; use the closest matching option above and pause if the installer shows a warning or a different disk than the 8 GB virtual disk.

This installs the operating system only. Open vSwitch will be installed and configured as the next part of Task 1. Keep Adapter 1 on NAT only until we have installed the needed package; then switch it to the planned Internal Network cable.

In PowerShell, after replacing the path with the ISO's actual location, run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\ubuntu-26.04.1-live-server-amd64.iso'
```

Compare the `Hash` value with the published value above. If they differ, do not use that file; download a fresh copy from Ubuntu and verify again.

## SSH access to `OSL-CORE-DIST` during setup

**Clipboard workflow:** These Ubuntu Server VMs are headless text consoles. VirtualBox Shared Clipboard requires Guest Additions and shares GUI clipboard content, so it is not the right route for these server consoles. Use SSH from Windows Terminal/PowerShell for copy/paste. For future VMs with a desktop, install matching Guest Additions and choose **Devices → Shared Clipboard → Host to Guest** to paste into the guest; choose **Bidirectional** only if the guest also needs to read the host clipboard. [VirtualBox clipboard documentation](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/guestadditions.html)

For initial setup, install OpenSSH Server in Ubuntu while Adapter 1 is still attached to VirtualBox NAT:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl is-active ssh
```

The VM targeted by a NAT port-forward must be powered on, have its NAT adapter connected, and have `sshd` running. Host port `2222` targets CORE-DIST; host port `2223` targets ACCESS-USER.

In VirtualBox, open this VM's **Settings → Network → Adapter 1 → Advanced → Port Forwarding** and add a rule:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---:|---|---:|
| `osl-core-ssh` | TCP | `127.0.0.1` | `2222` | *(blank)* | `22` |

From Windows PowerShell, connect with `ssh coredist@127.0.0.1 -p 2222`. Before accepting the first host key, compare its fingerprint with the value calculated on the VM console. Authenticate with the VM account password. This loopback-only rule accepts connections from this Windows host, not other devices on the LAN. Never forward SSH from the public Internet for this lab.

This is a temporary setup path while Adapter 1 uses NAT. When that adapter becomes the planned CORE-DIST-to-OPNsense cable, the NAT forward stops working. Before making that change, establish and validate a suitable isolated management path, or use the VirtualBox console; do not leave an unplanned NAT interface on the switch VM.

If Windows reports **connection refused**, check both ends: in Ubuntu, run `sudo systemctl enable --now ssh` and `sudo ss -lntp | grep ':22'` to confirm `sshd` listens on port 22. In VirtualBox, confirm Adapter 1 is enabled and attached to **NAT**, and that the TCP rule maps host `127.0.0.1:2222` to guest port `22` (guest IP blank). From Windows, `Test-NetConnection 127.0.0.1 -Port 2222` should show `TcpTestSucceeded: True` before retrying SSH.

If SSH reports **REMOTE HOST IDENTIFICATION HAS CHANGED**, do not bypass the warning blindly. From the Ubuntu VM console, calculate the server's Ed25519 fingerprint with `sudo ssh-keygen -y -f /etc/ssh/ssh_host_ed25519_key | ssh-keygen -lf -`. Compare it with the fingerprint in the SSH warning. Only if they match and this is the intended VM, remove the stale client record in Windows PowerShell with `ssh-keygen -R "[127.0.0.1]:2222"`, then reconnect and accept the verified key. If they do not match, stop and check which VM the NAT rule points to.

## Build `OSL-ACCESS-USER`

Create the second headless Ubuntu Server VM with **1 vCPU, 1.5 GB RAM during installation, and an 8 GB dynamically allocated disk**. Shut down CORE-DIST while installing this guest so only one Linux VM needs installation memory at a time. Attach only Adapter 1 as **NAT** for package downloads; do not attach the lab cables yet. Install Ubuntu with the same default choices described for `OSL-CORE-DIST`, using hostname `osl-access-user`, account `accessadmin`, and a unique passphrase. This is a separate VM and should have a different password. Unlike the first install, select **Install OpenSSH server** so SSH is available after reboot.

For immediate SSH directly from Windows, you can add this optional loopback-only NAT forwarding rule to ACCESS-USER before booting. It does not conflict with CORE-DIST because it uses a different host port:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---:|---|---:|
| `osl-access-ssh` | TCP | `127.0.0.1` | `2223` | *(blank)* | `22` |

If this optional rule is configured, connect directly from Windows with `ssh accessadmin@127.0.0.1 -p 2223` after verifying the host key. Otherwise, use the VirtualBox console for setup for now. The planned alternative is to connect to CORE-DIST on its existing SSH path and use it as an SSH jump host after the core-to-access link and management addressing are configured. Per-VM NAT does not let the guests reach each other by default, so a jump connection cannot work until that path exists. In the SSH session or console, ensure SSH and Open vSwitch are installed, then collect the interface map:

```bash
sudo apt update
sudo apt install -y openssh-server openvswitch-switch
sudo systemctl enable --now ssh
sudo systemctl is-active ssh openvswitch-switch
sudo ovs-vsctl show
ip -o link show
```

Compare each Linux interface MAC with the adapter MAC shown by VirtualBox before recording a mapping. Keep both switch VMs on temporary NAT until the switch software is installed and the port mapping is recorded. When the output is ready, update the [as-built config records](../configs/virtualbox/README.md).
