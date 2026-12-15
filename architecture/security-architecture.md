# Security Architecture

**Status: proposed enterprise lab design.** Security capabilities are staged; naming a tool in the design does not mean it is installed or effective.

## Perimeter and network enforcement

- OPNsense is the routed boundary between WAN, VPN pools, and internal VLANs. The Layer 2 switch carries VLANs and does not route around the firewall.
- Default deny applies between zones. Publish only the reverse proxy/load-balancer entry point from the internet.
- Apply outbound controls to servers and DMZ systems; allow-list third-party integrations where practical.
- The initial lab may use a single firewall and switch. This creates single points of failure and must not be described as high availability.

## Remote and privileged access

- Separate user remote access from administrator access using distinct VPN pools and rules.
- Require MFA for remote access where supported by the selected VPN and identity integration.
- User VPN sessions reach approved applications only. Admin sessions reach a PAW, then a jump host, then named management targets.
- Restrict firewall, switch, hypervisor, server, SIEM, and backup administration to the management path or local console.
- Keep authentication, authorization, and network reachability as separate controls; a VPN connection is not blanket authorization.

## Public application path and data

- Internet traffic terminates at the DMZ reverse proxy/load balancer and optional WAF.
- Keep WEB, APP, and DATA in separate zones. A database accepts connections only from its approved application workload.
- Use synthetic lab data. Do not place real personal, financial, customer, or employer data in the project.
- Store credentials in a secrets manager or protected local vault; never commit them, exports containing secrets, or private keys.

## Identity and infrastructure

- Select one directory architecture. Active Directory Domain Services is the candidate for a Windows-focused enterprise lab; FreeIPA is an alternative for a Linux-focused design.
- Central DNS, DHCP, time, and identity dependencies should be documented and tested before the application stack depends on them.
- Protect administrator identities separately from ordinary user identities. Use least privilege and separate admin accounts for the lab where feasible.

## Detection and monitoring

### Suricata

Use IDS mode first. Decide whether Suricata runs on the firewall or as a passive sensor. Document exactly which interfaces it observes and how traffic reaches it. For passive sensing, configure and test a TAP/SPAN feed; do not claim visibility into all east-west traffic without evidence. Evaluate IPS mode only after throughput, alert quality, and false positives are understood.

### Local log collection and deferred Wazuh

Start with a lightweight syslog collector in the SOC VLAN and forward selected endpoint, identity, firewall, switch, IDS, and application events. Wazuh all-in-one is deferred to a separate host because its published quickstart recommendation is 8 GB RAM and 4 vCPU, which does not fit alongside this PC's firewall and switch path. If a separate Wazuh host is added, define its routed path, agent ports, storage retention, dashboard access, and backup plan before enrollment.

## Backups and recovery

- Keep backup storage in its own zone with restricted write and administrative paths.
- Protect backup credentials separately from domain/admin credentials where feasible.
- Validate integrity and restore a service from backup. A successful job alone is not proof of recoverability.

## Cloud and third parties

- Treat cloud routes, SaaS identities, and vendor APIs as separate trust boundaries.
- Limit site-to-site VPN routes to required prefixes and services.
- Scope API credentials and egress to the specific integration; log and rotate credentials.
- Define cloud control-plane logs and incident ownership before connecting a real account.

## Assurance

Every stage has a set of allowed and denied tests in the [communication matrix](communication-matrix.md). Keep sanitized evidence with date/commit, source, destination, service, expected result, observed result, and relevant log. Review firewall rules, identities, exposed services, and backup restores after significant changes.
