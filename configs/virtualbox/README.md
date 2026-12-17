# VirtualBox Configuration Records

Record sanitized VM names/roles, VirtualBox version, assigned CPU/RAM/disk, adapter type, network attachment, and cable mapping here after each VM is created. Do not copy the full machine `.vbox` file into the repository; it can contain host-specific paths and identifiers.

Current status: `OSL-CORE-DIST`, `OSL-ACCESS-USER`, `OSL-OPNSENSE`, and `OSL-USER-ENDPOINT` are installed; see the [CORE-DIST](osl-core-dist.md), [ACCESS-USER](osl-access-user.md), [endpoint](osl-user-endpoint.md), and [OPNsense](../opnsense/osl-opnsense.md) records. The switch bridges are configured and the user reports a successful untagged endpoint-to-OPNsense ping after setting OPNsense Adapter 2 and endpoint Adapter 1 Promiscuous Mode to Deny. VLAN 10 and full policy validation remain pending.
