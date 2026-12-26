# VirtualBox Configuration Records

Record sanitized VM names/roles, VirtualBox version, assigned CPU/RAM/disk, adapter type, network attachment, and cable mapping here after each VM is created. Do not copy the full machine `.vbox` file into the repository; it can contain host-specific paths and identifiers.

Current status: all four Stage 1 VMs are installed. The three Internal Network pairs and OVS bridges are confirmed. Both switch uplinks carry VLAN 10; the ACCESS-USER endpoint port is access VLAN 10; OPNsense LAN is `10.60.10.1/24` on VLAN 10. Endpoint static addressing and full path/policy validation remain pending. Endpoint Adapter 1 is disabled; its active cable is Adapter 2.
