# Endpoint baseline check — 2026-12-17

## Scope

Initial address and route observation for `OSL-USER-ENDPOINT`, before VLAN 10 is configured. The endpoint is intended to connect through `OSL-ACCESS-USER` and `OSL-CORE-DIST` to OPNsense.

## Observed

- On ACCESS-USER, `ovs-vsctl show` listed `enp0s8` and `enp0s9` as ports under bridge `br0`. `ip -o link show` reported both interfaces `UP,LOWER_UP`; this confirms OVS membership and local link carrier, not end-to-end frame forwarding.
- On CORE-DIST, `ovs-vsctl show` also listed `enp0s8` and `enp0s9` under bridge `br0`, with OVS version 3.7.1. Its NAT management interface `enp0s3` is not a bridge port.
- `ip -br addr` showed loopback with `127.0.0.1/8` and `::1/128`.
- The guest interface `enp0s8` was administratively `UP` and had an IPv6 link-local address (`fe80::/64`). No IPv4 address was shown.
- `ip link show enp0s8` reported `UP,LOWER_UP`; `networkctl status` reported `Gained carrier` and `Gained IPv6LL`, while the link remained `degraded (configuring)`. This confirms the guest sees link carrier, but does not prove the endpoint and switch adapters are attached to the intended VirtualBox Internal Network.
- A temporary IPv4 address `192.168.1.10/24` was added to `enp0s8`. `ip -4 route` then showed the connected route `192.168.1.0/24 dev enp0s8`.
- `ping -c 3 192.168.1.1` returned `Destination Host Unreachable` from `192.168.1.10` for all three requests. No echo replies were received.
- A later `ip neigh show 192.168.1.1` showed a neighbor entry on `enp0s8` whose MAC matches OPNsense Adapter 2; its state was `STALE`. Linux retains a resolved neighbor entry in this state until it needs to confirm it again. This is evidence that ARP resolution to the expected firewall MAC has since occurred, but ICMP reachability still needs a retry with all four VMs running.
- The latest two endpoint ping attempts showed 100% packet loss without a printed `Destination Host Unreachable` line. Immediately afterward, `ip neigh show 192.168.1.1` still listed the expected OPNsense LAN MAC on `enp0s8`, with state `DELAY`. This is a cached neighbor mapping, not proof that ICMP echo traffic or replies traversed the path.
- A capture on OPNsense `le1` using `tcpdump -ni le1 'arp or icmp'` observed an ARP request for `192.168.1.1` from `192.168.1.168`, followed by OPNsense's ARP reply with the expected LAN MAC. No ICMP packet appeared in that capture. The source `192.168.1.168` has not yet been confirmed as the endpoint's current address, and the capture may not have overlapped the ping.
- A subsequent endpoint check confirmed `enp0s8` now has both `192.168.1.10/24` (the temporary manual address) and `192.168.1.168/24` (a DHCP address). The IPv4 route table includes a DHCP-provided default route via `192.168.1.1` with source `192.168.1.168`, plus the connected `192.168.1.0/24` route. The `.168` address matches the source seen in the OPNsense ARP capture.
- The temporary `192.168.1.10/24` address was removed; the endpoint then showed only `192.168.1.168/24` on `enp0s8`. The subsequent ping targeted `192.168.1.10`, not the OPNsense gateway `192.168.1.1`, so that result is not a gateway reachability test.
- After removing the temporary address, the user retried the ping to `192.168.1.1` and again reported 100% packet loss. The endpoint now has one clear DHCP source address, so this is a valid failed ICMP gateway test.
- The user initially reported setting Promiscuous Mode to **Deny** on OPNsense Adapter 2 and endpoint Adapter 1 before the ping began succeeding. Later VirtualBox output showed endpoint Adapter 1 disabled (`nic1=none`), so that change did not affect the active endpoint path; the exact cause of the improvement is not established. The successful ping is user-reported; its packet output and RTT were not captured.
- Before the VirtualBox setting changes, synchronized captures on OPNsense `le1` and ACCESS-USER `enp0s9` showed no ICMP packets during the failed ping. These are pre-fix observations; the endpoint path later passed an untagged ping.

- `VBoxManage showvminfo --machinereadable` confirmed all three Internal Network pairs have matching names and both ends cable-connected: OPNsense Adapter 2/Core Adapter 3 (`LAB-PROOF-OPN-CORE`), Core Adapter 2/Access Adapter 2 (`LAB-PROOF-CORE-ACCESS`), and Access Adapter 3/endpoint Adapter 2 (`LAB-PROOF-ACCESS-ENDPOINT`). Endpoint Adapter 1 is disabled; Adapter 2 MAC matches guest `enp0s8`.
- After the cable pairing was confirmed, the user reports a successful untagged ping from the endpoint to `192.168.1.1`. The user-reported Deny setting on endpoint Adapter 1 did not affect the active data path because Adapter 1 is disabled; the cause of the ping becoming successful is not isolated to one setting.
## Result

**Pass — temporary untagged ICMP gateway baseline.** The user reports that the endpoint ping to OPNsense `192.168.1.1` succeeds. DHCP/ARP also succeeded. Exact ping output and RTT were not captured. VLAN 10, Internet access, and policy-denial checks remain unvalidated.

## VLAN 10 configuration checkpoint

- On ACCESS-USER, user-provided `ovs-vsctl show` output showed `enp0s8` with `trunks: [10]` and `enp0s9` with `tag: 10`. The latter is the endpoint-facing access port.
- On CORE-DIST, user-provided `ovs-vsctl show` output showed `enp0s8` and `enp0s9` with `trunks: [10]`.
- OPNsense console output showed WAN `le0` using DHCPv4 `10.0.2.15/24` and DHCPv6, and LAN `le1_vlan10` at `10.60.10.1/24`.
- The OPNsense console displayed the HTTPS URL `https://10.60.10.1`. Browser access was not tested.
- These observations confirm the VLAN configuration exists on both OVS switches and OPNsense. They do not yet prove that endpoint frames traverse the tagged trunks or that the endpoint can reach its gateway.

**Result — configuration checkpoint passed.** VLAN 10's access-port, trunk, and gateway settings are configured. The later endpoint ping result is recorded below; no packet capture has been taken after the VLAN change.

## VLAN 10 endpoint gateway check

- The endpoint's IPv4 address was set temporarily to `10.60.10.100/24` on `enp0s8`, and its default route was set via `10.60.10.1` on that interface.
- The user reports `ping -c 4 10.60.10.1` completed with 0% packet loss. Exact output and RTT were not captured.
- This confirms the user-observed endpoint-to-gateway path over VLAN 10. The address and route were applied with runtime `ip` commands and will not survive reboot until made persistent.

**Result — VLAN 10 gateway ping passes (user-reported); persistent endpoint configuration and remaining path checks are pending.**

## Next evidence

Record a persistent endpoint network configuration. Then validate outbound Internet through OPNsense and the intended management/inbound restrictions. Capture the relevant command output and packet evidence before marking the path validated.
