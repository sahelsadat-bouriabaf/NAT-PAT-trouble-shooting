# NAT command cheat sheet (Cisco IOS / IOS XE)

## Configuration

| Command | Purpose |
|---|---|
| `ip nat inside` | (interface) mark the LAN-facing interface |
| `ip nat outside` | (interface) mark the internet-facing interface |
| `access-list 1 permit 192.168.1.0 0.0.0.255` | Select which inside hosts are translated |
| `ip nat inside source list 1 interface g0/0/0 overload` | PAT using the outside interface address |
| `ip nat pool PUB 203.0.113.30 203.0.113.40 netmask 255.255.255.0` | Define a pool of public addresses |
| `ip nat inside source list 1 pool PUB` | Dynamic NAT from the pool |
| `ip nat inside source list 1 pool PUB overload` | PAT using the pool |
| `ip nat inside source static 192.168.1.20 203.0.113.20` | Static NAT (one-to-one) |
| `ip nat inside source static tcp 192.168.1.20 80 203.0.113.5 80` | Static PAT / port forwarding (one port only) |
| `ip route 0.0.0.0 0.0.0.0 203.0.113.1` | Default route to the ISP |

## Verification

| Command | Shows |
|---|---|
| `show ip nat translations` | Translation table: inside global/local, outside local/global |
| `show ip nat translations verbose` | Same, with timers and flags |
| `show ip nat statistics` | Inside/outside interfaces, hits, misses, mappings |
| `show access-lists` | ACL entries and match counters |
| `show ip route` | Routing table, gateway of last resort |
| `show running-config \| include ip nat` | All NAT lines in the configuration |
| `clear ip nat translation *` | Delete dynamic translations |
| `debug ip nat` / `undebug all` | Live translations (lab only) |

## Facts to remember

- `overload` = PAT. Many hosts share one public IP, separated by port number.
- Static entries are always in the table. Dynamic entries appear only with traffic and time out.
- PAT works for sessions started **inside**. Inbound access needs static NAT or port forwarding.
- NAT doesn't replace routing. The router still needs a route to the destination.
