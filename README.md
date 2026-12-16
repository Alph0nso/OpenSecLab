# OpenSecLab

OpenSecLab is my amateur, self-directed project for learning networking and cybersecurity before university. I’m using it to study how an enterprise-style network is designed, built, secured, and documented in a VirtualBox lab. It is a learning project, not a production network or a claim of professional experience.

## Current status

This repository is currently a design project. The old LAB-LAN/LAB-DEV networks and their VMs, along with the prior six-zone proposal, are not part of the new target. The new target includes a fresh DEV zone as part of its enterprise segmentation. Generation 1 notes remain under `history/` only as historical material. No new enterprise VM or service is claimed as deployed.

The new target is a logical enterprise architecture built in VirtualBox. The topology uses OPNsense for routing and policy, a hierarchy of Linux/Open vSwitch VMs for core/distribution and access switching, an enterprise directory service, Linux/Windows workloads, and Suricata for network detection. Local centralized logging starts with syslog; full Wazuh SIEM is deferred to a separate host. The design stays within four GUI-visible adapters per VM and grows by adding switch VMs. The [hardware profile](architecture/README.md#hardware-fit-for-the-current-pc) stages the active workloads to fit this PC.

## Architecture documents

- [Architecture overview and build stages](architecture/README.md)
- [Enterprise topology](architecture/topology.md)
- [Network zones](architecture/network-zones.md)
- [Addressing plan](architecture/ip-addressing.md)
- [Traffic policy matrix](architecture/communication-matrix.md)
- [Security architecture](architecture/security-architecture.md)
- [Learning wiki and build guide](wiki/README.md)

## Design priorities

- Separate user, development, DMZ, application, data, infrastructure, management, SOC, guest, and backup traffic.
- Route inter-zone traffic through the firewall and document the allowed flows.
- Provide distinct paths for ordinary remote access and privileged administration.
- Separate public service ingress from application and database tiers.
- Send network, endpoint, identity, and cloud events to a monitoring environment.
- Build and validate one layer at a time; keep design, deployment, and evidence status distinct.

## Repository layout

```text
OpenSecLab/
├── README.md
├── architecture/       # New enterprise target design
├── configs/            # Sanitized, as-built configuration records
├── scripts/            # Reviewed helper and setup scripts
├── validation/         # Test plans, results, and sanitized evidence
├── wiki/               # Self-study guide and staged learning path
└── history/            # Prior lab and superseded proposals
```

Only record implementation details after they are built. The [wiki](wiki/README.md) teaches the concepts and guides the labs; `configs/` stores sanitized configuration artifacts, `scripts/` stores reusable code, and `validation/` records actual test results. Never commit credentials, personal data, VM disks, or unredacted configuration exports.
