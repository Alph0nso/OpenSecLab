# VirtualBox Configuration Records

Record sanitized VM names/roles, VirtualBox version, assigned CPU/RAM/disk, adapter type, network attachment, and cable mapping here after each VM is created. Do not copy the full machine `.vbox` file into the repository; it can contain host-specific paths and identifiers.

Current status: `OSL-CORE-DIST`, `OSL-ACCESS-USER`, and `OSL-OPNSENSE` are installed; see the [CORE-DIST](osl-core-dist.md), [ACCESS-USER](osl-access-user.md), and [OPNsense](../opnsense/osl-opnsense.md) records. The switch and firewall cables are attached, but OVS bridges and end-to-end forwarding remain unconfigured and untested. The endpoint cable is still planned in the [wiki](../../wiki/01-first-vlan-path.md).
