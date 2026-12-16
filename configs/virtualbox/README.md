# VirtualBox Configuration Records

Record sanitized VM names/roles, VirtualBox version, assigned CPU/RAM/disk, adapter type, network attachment, and cable mapping here after each VM is created. Do not copy the full machine `.vbox` file into the repository; it can contain host-specific paths and identifiers.

<<<<<<< HEAD
Current status: `OSL-CORE-DIST` and `OSL-ACCESS-USER` have Ubuntu Server and Open vSwitch installed, with Adapter 1 mapped in each VM; see the [CORE-DIST](osl-core-dist.md) and [ACCESS-USER](osl-access-user.md) records. The Stage 1 cable connections remain to be built and validated. The cable map in the [wiki](../../wiki/01-first-vlan-path.md) remains proposed until those links are configured and tested.
=======
Current status: `OSL-CORE-DIST` is installed with Open vSwitch and its first interface is mapped; see the [CORE-DIST as-built record](osl-core-dist.md). `OSL-ACCESS-USER` and the Stage 1 cable connections are not built yet. The Stage 1 cable map in the [wiki](../../wiki/01-first-vlan-path.md) remains proposed until those links are configured and validated.
>>>>>>> 6c660865e55a9a0d38328da9d029a81db12ac4c4
