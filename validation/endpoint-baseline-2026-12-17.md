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
- The user reports setting Promiscuous Mode to **Deny** on OPNsense Adapter 2 and OSL-USER-ENDPOINT Adapter 1, after which `ping -c 3 192.168.1.1` from the endpoint succeeded. The exact reply lines and RTT were not captured. This is a pass for the temporary untagged endpoint-to-OPNsense baseline; it does not validate VLAN 10 or Internet/policy behavior.
- An OPNsense capture using `tcpdump -ni le1 icmp` was active while the endpoint ping ran. It ended with `0 packets captured`, `4 packets received by filter`, and `0 packets dropped by kernel`; no ICMP lines were shown. Thus the capture did not observe the endpoint's echo requests or replies on OPNsense LAN. The next check is at ACCESS-USER's endpoint-facing port.
- A capture using `tcpdump -ni enp0s9 icmp` on ACCESS-USER was also run during the endpoint ping and showed no packets captured. The ICMP request has not been observed at either the access edge or OPNsense; confirm the endpoint NIC-to-VirtualBox-adapter mapping and internal network attachment before changing OVS or firewall settings.

## Result

**Pass — temporary untagged ICMP gateway baseline.** After setting Promiscuous Mode to **Deny** on OPNsense Adapter 2 and endpoint Adapter 1, the user reports that the endpoint ping to OPNsense `192.168.1.1` succeeds. DHCP/ARP also succeeded. Earlier failed captures predate this setting change. Exact ping output and remaining adapter attachment details still need to be recorded. VLAN 10, Internet access, and policy-denial checks remain unvalidated.

## Next evidence

Compare the endpoint guest MAC for `enp0s8` with its VirtualBox adapter configuration. Confirm that adapter's Internal Network exactly matches ACCESS-USER Adapter 3 (`LAB-PROOF-ACCESS-ENDPOINT`). Do not change VLAN or firewall settings until the endpoint-to-access attachment is verified.
