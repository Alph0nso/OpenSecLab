# OpenSecLab Documentation

This directory is the technical knowledge base for OpenSecLab. It explains the lab's architecture, design decisions, implementation, troubleshooting, and lessons learned. Practical experiment procedures and results remain in [`labs/`](../labs/).

## Architecture and implementation

- [Network architecture and current implementation](architecture/topology.md) — router interfaces, internal subnets, forwarding and firewall policy, outbound NAT, DNS, addressing, and persistence.
- [Network topology diagram](../diagrams/network-topology.mmd) — visual overview of the router, networks, clients, and traffic policy.

## Stage 1 lab records

These records document practical commands, observations, and results. They complement the knowledge base rather than duplicate it.

- [01 — Network connectivity](../labs/stage-01-networking/01-network-connectivity.md) — ICMP reachability and packet observation.
- [02 — ARP investigation](../labs/stage-01-networking/02-arp-investigation.md) — local IPv4-to-MAC address resolution.
- [03 — DNS investigation](../labs/stage-01-networking/03-dns-investigation.md) — DNS resolution and packet capture in the earlier lab setup.
- [04 — DHCP investigation](../labs/stage-01-networking/04-dhcp-investigation.md) — DHCP observed on the VirtualBox NAT interface; this does not document an internal lab DHCP service.
- [05 — Inter-subnet routing and NAT](../labs/stage-01-networking/05-routing-and-nat.md) — Stage 1 routing, firewall policy, outbound NAT, DNS, persistence, and packet-capture validation.

## Knowledge-base coverage

The topology document currently records the implemented architecture and policy. As the project develops, design decisions, troubleshooting guidance, and lessons learned can be added here as focused knowledge-base documents and linked from this index. Lab records should continue to hold experiment-specific commands and observations.
