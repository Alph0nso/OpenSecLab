# Configuration Artifacts

Store readable, sanitized records of the configuration we actually build. These files are the as-built record; the proposed settings remain in `architecture/` until implemented.

## Component folders

- [`virtualbox/`](virtualbox/README.md) — VM resource settings, adapter mappings, and Internal Network cable names.
- [`opnsense/`](opnsense/README.md) — interface/VLAN mapping, firewall rule summaries, and sanitized configuration notes.
- [`openvswitch/`](openvswitch/README.md) — bridge, port, VLAN, and forwarding configuration for the Linux switch VMs.
- [`endpoints/`](endpoints/README.md) — client/server network settings and relevant service configuration.

## Safety and provenance

- Save a configuration only after the corresponding VM has been configured.
- Label each file with VM role, software version, date, and status: draft, implemented, or validated.
- Remove passwords, secret keys, VPN credentials, tokens, public addresses, and personal host paths before committing.
- Keep the source command or UI location and a short explanation of each setting so a learner can reproduce it.
- Do not commit VM disk files, full unredacted firewall exports, or machine-specific `.vbox` files. The repository `.gitignore` excludes common VM artifacts.
