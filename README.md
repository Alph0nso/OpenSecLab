# OpenSecLab

OpenSecLab is a clean-slate enterprise network and defensive security lab. The goal is to design and build a complete, segmented organization network with controlled user and remote access, perimeter security, a DMZ, application tiers, identity services, privileged administration, centralized monitoring, and cloud/third-party integration.

The network diagram and layered scope are informed by [Understanding a Complete Network Diagram](https://www.linkedin.com/posts/karishma-shaik-b25666220_understanding-a-complete-network-diagram-activity-7413912341718790144-V087/). That post is a reference for the kinds of layers to include; this repository defines the project’s own proposed design.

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
├── wiki/               # Self-study guide and staged learning path
└── history/            # Prior lab and superseded proposals
```

Implementation, configurations, validation records, and evidence directories will be added as those project artifacts are created.
