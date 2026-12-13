# Domain Name System (DNS)

## 1. Overview

The Domain Name System (DNS) translates human-readable domain names into IP addresses.

For example, when a client requests `google.com`, it can query a DNS resolver to obtain the IP addresses associated with that domain.

OpenSecLab uses an external DNS resolver rather than operating an internal DNS server.

This document explains the DNS configuration, resolution process, packet flow, and verification performed during Stage 1.

## 2. DNS Architecture

Both internal clients use Cloudflare's public DNS resolver.

| Component | Configuration |
|---|---|
| LAB-LAN client | 1.1.1.1 |
| LAB-DEV client | 1.1.1.1 |
| DNS provider | Cloudflare |
| DNS transport | Primarily UDP port 53 for the observed queries |
| Internal DNS server | Not implemented |

The clients send DNS requests directly to `1.1.1.1`, using the Ubuntu-Lab router as their default gateway.

The router forwards the requests and applies outbound NAT.

## 3. How DNS Resolution Works

Consider a client requesting the IP address for `google.com`.

1. The application asks the operating system to resolve `google.com`.
2. The client checks its configured name-resolution mechanisms.
3. A DNS query is sent to the configured resolver, `1.1.1.1`.
4. Because the resolver is outside the client's local subnet, the packet is sent to the default gateway.
5. Ubuntu-Lab forwards the request through its external interface.
6. The NAT rule translates the source address.
7. Cloudflare's resolver processes the query and returns a DNS response.
8. The router forwards the response to the originating client.

DNS resolution and IP routing are separate processes. DNS provides address information; routing determines how packets reach the destination.

## 4. DNS Packet Structure

A DNS query contains information identifying the requested domain and record type.

Two record types were observed during our investigation.

### A Record

An A record maps a domain name to an IPv4 address.

### AAAA Record

An AAAA record maps a domain name to an IPv6 address.

A DNS response containing an AAAA record does not prove that the client has working IPv6 connectivity. It only confirms that an IPv6 address was returned by DNS.

## 5. DNS Configuration

The internal clients use:

```text
nameserver 1.1.1.1
```

The router also runs `systemd-resolved`, which provides local DNS stub resolver functionality.

Its loopback listeners include:

```text
127.0.0.53
127.0.0.54
```

These addresses are local to the router. They are not an internal DNS service exposed to LAB-LAN or LAB-DEV.

Therefore, the router's `systemd-resolved` configuration should not be confused with the DNS configuration used by the internal clients.

## 6. DNS Packet Investigation

DNS traffic was observed using `tcpdump` on the router's LAB-LAN interface.

Command:

```bash
sudo tcpdump -ni enp0s8 'udp port 53'
```

The investigation produced the following output:

```text
192.168.10.10 > 1.1.1.1: A? google.com
1.1.1.1 > 192.168.10.10: A 142.251.221.174

192.168.10.10 > 1.1.1.1: AAAA? google.com
1.1.1.1 > 192.168.10.10: AAAA 2404:6800:4007:830::200e
```

The output demonstrated:

- The client sent DNS queries to `1.1.1.1`.
- The queries requested both A and AAAA records.
- The resolver returned IPv4 and IPv6 address information.
- The traffic was visible on the LAB-LAN interface before outbound NAT.

The packet capture showed the client's original source address, `192.168.10.10`.

On the router's external interface, forwarded traffic after masquerading uses the router's outgoing address, `10.0.2.15`.

## 7. DNS and NAT Relationship

DNS queries from internal clients pass through the router.

Before NAT:

| Field | Value |
|---|---|
| Source IP | 192.168.10.10 |
| Destination IP | 1.1.1.1 |
| Destination port | 53 |

After outbound masquerading:

| Field | Value |
|---|---|
| Source IP | 10.0.2.15 |
| Destination IP | 1.1.1.1 |
| Destination port | 53 |

The destination remains unchanged, while the source address is translated.

Connection tracking allows the corresponding DNS response to return to the original client.

## 8. Verification

The DNS configuration and behaviour were investigated using several commands.

### Inspect resolver configuration

```bash
cat /etc/resolv.conf
```

This displays the resolver configuration exposed through that file. On systems using a resolver manager, it may be a symbolic link or generated file.

### Query DNS directly

```bash
dig google.com @1.1.1.1
```

This sends a DNS query directly to Cloudflare's resolver.

### Query an IPv4 record

```bash
dig A google.com @1.1.1.1
```

### Query an IPv6 record

```bash
dig AAAA google.com @1.1.1.1
```

### Observe DNS packets

```bash
sudo tcpdump -ni enp0s8 'udp port 53'
```

These checks confirmed that the client could resolve external domain names and that DNS requests and responses passed through the router.

## 9. Limitations

The current DNS design has several limitations:

- No dedicated internal DNS server.
- No centrally managed internal DNS records.
- No local domain-name resolution for lab machines through a custom DNS zone.
- Clients depend on an external DNS resolver.
- DNS traffic is not centrally logged or monitored.

A future extension could introduce an internal DNS service to provide local name resolution and centralized DNS logging.

## 10. Related Documentation

- [Stage 1 Overview](README.md)
- [Network Addressing](network-addressing.md)
- [IP Routing](routing.md)
- [Firewall](firewall.md)
- [NAT](nat.md)
- [Historical project architecture](../../../original-project.md)
- [DNS Investigation Lab Record](../../labs/stage-01-networking/03-dns-investigation.md)
- [Routing and NAT Lab Record](../../labs/stage-01-networking/05-routing-and-nat.md)