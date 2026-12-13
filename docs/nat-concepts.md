# NAT concepts, explained with this lab

## Why NAT is needed

Private ranges (RFC 1918) are not routed on the internet:

| Range | Prefix |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

In this lab the ISP router has no route to 192.168.1.0/24. A reply to a private address has nowhere to go, so R1 must replace the private source address with a public one on the way out, and reverse it for the replies.

## The three NAT types

| Type | Mapping | In this lab | Typical use |
|---|---|---|---|
| Static NAT | 1 private ↔ 1 public, permanent | WEB 192.168.1.20 ↔ 203.0.113.20, MAIL .25 ↔ 203.0.113.25 | Servers reachable from the internet |
| Dynamic NAT | private → next free address in a pool | Ticket 03 (pool PUB) | Rare today, the pool can run out |
| PAT / overload | many private → 1 public, separated by port | PC1, PC2 → 203.0.113.5 | Almost every home and office |

## The four address terms

Two questions decide each term:
- **Inside / outside**: where is the device? In our network, or outside it?
- **Local / global**: from which side is the address seen? From inside, or from the internet?

Example: PC1 pings 8.8.8.8 through PAT.

| Term | Meaning | Value in this lab |
|---|---|---|
| Inside local | Our host's address as seen inside | 192.168.1.10 |
| Inside global | Our host's address as seen on the internet | 203.0.113.5 |
| Outside local | The remote host's address as seen inside | 8.8.8.8 (usually the same as outside global) |
| Outside global | The remote host's real public address | 8.8.8.8 |

These are exactly the four columns of `show ip nat translations`:

```
Pro  Inside global     Inside local      Outside local   Outside global
icmp 203.0.113.5:1     192.168.1.10:1    8.8.8.8:1       8.8.8.8:1
icmp 203.0.113.5:2     192.168.1.11:1    8.8.8.8:1       8.8.8.8:2
```

Both PCs share inside global 203.0.113.5. The number after the colon (port, or ICMP identifier for ping) keeps the sessions apart. That's PAT.

## Order of operations on R1

1. Packet arrives on an **inside** interface from 192.168.1.10.
2. R1 does the **routing** lookup (default route → G0/0/0, an outside interface).
3. The source matches **ACL 1**, so R1 translates it to 203.0.113.5:port and records the entry.
4. The reply arrives on the **outside** interface for 203.0.113.5:port.
5. R1 finds the entry, translates the destination back to 192.168.1.10, and routes it into the LAN.
