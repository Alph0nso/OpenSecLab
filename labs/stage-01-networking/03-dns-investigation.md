
# DNS Investigation

## 1. Objective

Understand how DNS translates domain names into IP addresses and observe DNS traffic using tcpdump.

## 2. Lab Environment

| Component | Details |
|---|---|
| Host | Windows 11 |
| Virtualization | VirtualBox |
| DNS client | Ubuntu Server |
| DNS resolver | systemd-resolved |
| DNS stub resolver | 127.0.0.53 |
| Upstream DNS observed | 192.168.1.1 |

## 3. Tools Used

- dig
- tcpdump
- resolvectl
- systemd-resolved

## 4. Commands Used

```bash
resolvectl status
dig ubuntu.com A
dig ubuntu.com AAAA
resolvectl statistics
sudo tcpdump -i enp0s3 -nn 'udp port 53'
```

## 5. Observations

- DNS resolution was successful.
- Both A and AAAA queries were tested.
- The local DNS stub resolver was 127.0.0.53.
- The upstream DNS server observed was 192.168.1.1.
- DNS queries and responses were observed on enp0s3 using tcpdump.
- Resolver statistics showed cache hits and misses.

## 6. Technical Findings

- DNS translates human-readable domain names into IP addresses.
- A records provide IPv4 address information.
- AAAA records provide IPv6 address information.
- systemd-resolved provides local DNS resolution services.
- DNS commonly uses UDP port 53 for queries and responses.

## 7. Conclusion

The experiment demonstrated DNS resolution on Ubuntu and showed how DNS queries and responses can be observed through packet capture.
