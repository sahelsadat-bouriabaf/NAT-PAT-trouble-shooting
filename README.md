# NAT and PAT Lab with Troubleshooting (Cisco)

A Cisco Packet Tracer lab for the internet edge of the Bologna branch of **Northbridge Logistics**, the fictional company from my other network projects. The branch uses private addresses inside, so the edge router has to translate them:

- **PAT (NAT overload)** lets every office PC share one public IP address.
- **Static NAT** publishes the web server and the mail server on fixed public IPs.
- **Five troubleshooting tickets** cover the faults that break NAT most often in real networks.

> Part of my CCNA (200-301) preparation. Related projects:
> [dhcp-dns-troubleshooting](https://github.com/sahelsadat-bouriabaf/dhcp-dns-troubleshooting) ·
> [northbridge-hq-network](https://github.com/sahelsadat-bouriabaf/northbridge-hq-network) ·
> [northbridge-wan-ospf](https://github.com/sahelsadat-bouriabaf/northbridge-wan-ospf)

## Topology

```
   INSIDE 192.168.1.0/24                     OUTSIDE (simulated internet)

   PC1  .10                                         SRV-INTERNET 8.8.8.8
   PC2  .11                                                 |
   WEB  .20  (static NAT -> 203.0.113.20)            8.8.8.1 g0/0/1
   MAIL .25  (static NAT -> 203.0.113.25)                   |
      \  |  /                                               |
      [SW1]                                                 |
        | g0/0/1 192.168.1.1        g0/0/0 203.0.113.5     |  g0/0/0 203.0.113.1
        +-------------[ R1 ]--------------------------[ ISP ]
           ip nat inside          ip nat outside            | g0/0/2 198.51.100.1
                                                            |
                                                   INTERNET-USER 198.51.100.7
```

| Device | Interface | IP address | Role |
|---|---|---|---|
| R1 | G0/0/1 | 192.168.1.1/24 | Gateway for the LAN, **NAT inside** |
| R1 | G0/0/0 | 203.0.113.5/24 | Link to ISP, **NAT outside** |
| ISP | G0/0/0 | 203.0.113.1/24 | Provider router |
| ISP | G0/0/1 | 8.8.8.1/24 | Simulated internet server network |
| ISP | G0/0/2 | 198.51.100.1/24 | Simulated internet user network |
| PC1, PC2 | NIC | 192.168.1.10, .11 | Office users (PAT) |
| WEB | NIC | 192.168.1.20 | Web server, published as 203.0.113.20 |
| MAIL | NIC | 192.168.1.25 | Mail server, published as 203.0.113.25 |
| SRV-INTERNET | NIC | 8.8.8.8 | "Internet" server used for tests |
| INTERNET-USER | NIC | 198.51.100.7 | External user who visits the web server |

The ISP router has **no routes to 192.168.1.0/24**, just like the real internet. Traffic from the LAN only works if R1 translates it.

## What the lab shows

| Topic | Configuration |
|---|---|
| Inside / outside interfaces | `ip nat inside` on G0/0/1, `ip nat outside` on G0/0/0 |
| PAT | `access-list 1` + `ip nat inside source list 1 interface g0/0/0 overload` |
| Static NAT | `ip nat inside source static 192.168.1.20 203.0.113.20` (and .25 for mail) |
| Default route | `ip route 0.0.0.0 0.0.0.0 203.0.113.1` |
| Verification | `show ip nat translations`, `show ip nat statistics`, `show access-lists` |

The four NAT address terms (inside local, inside global, outside local, outside global) are explained with this lab's addresses in [docs/nat-concepts.md](docs/nat-concepts.md).

## Troubleshooting tickets

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| [01](tickets/ticket-01-inside-outside-swapped.md) | Nobody reaches the internet, 0 NAT hits | `ip nat inside` / `outside` on the wrong interfaces | Swap them |
| [02](tickets/ticket-02-acl-mismatch.md) | Nobody reaches the internet, interfaces correct | NAT ACL permits the wrong subnet | Correct the ACL |
| [03](tickets/ticket-03-missing-overload.md) | Only one PC at a time gets out | Dynamic NAT pool of 1 address, no `overload` | Add `overload` |
| [04](tickets/ticket-04-no-default-route.md) | Router replies "Destination host unreachable" | No default route to the ISP | Add `ip route 0.0.0.0 0.0.0.0` |
| [05](tickets/ticket-05-publish-mail-server.md) | Mail server not reachable from the internet | No static mapping | Add static NAT |

My diagnosis order for NAT problems: [docs/methodology.md](docs/methodology.md)

## Repository structure

```
configs/
  R1-working.txt         final, correct edge router configuration
  ISP.txt                provider router (no routes to private networks)
  end-devices.md         IP settings for every PC and server
  broken/                faulty configs used to recreate each ticket
tickets/                 one report per ticket: symptom, diagnosis, cause, fix, verification
docs/
  nat-concepts.md        NAT types and the four address terms, using this lab's IPs
  methodology.md         step-by-step NAT troubleshooting order
  build-guide.md         how to rebuild the lab in Packet Tracer + test plan
  fault-injection.md     how to break the lab again to practise
  command-cheatsheet.md  NAT configuration and verification commands
screenshots/             Packet Tracer evidence
```

## Key lessons

- Mark **inside and outside first**. If they're swapped, nothing is translated and the hit counter stays at 0.
- The **ACL decides who gets translated**. If it doesn't match the real LAN subnet, there are no matches and no translations.
- Without **`overload`**, each public address serves one host at a time.
- NAT only rewrites addresses. The router still needs a **route** (usually a default route) to forward the packet.
- Servers that must be reachable from the internet need **static NAT** (a fixed public IP).
- Always verify with **`show ip nat translations`**, not only with a successful ping.

## What I learned

_To be written after building the lab myself: what went wrong at first, what surprised me in the translation table, and what I would do differently._

## Status

- [x] Design, addressing and configurations
- [x] Ticket reports and methodology
- [ ] Built and verified in Packet Tracer
- [ ] Screenshots added

## Tools

Cisco Packet Tracer · Cisco IOS XE (ISR 4331) · Windows command prompt

---
Lab environment only. 203.0.113.0/24 and 198.51.100.0/24 are documentation address ranges (RFC 5737). 8.8.8.8 is used here only as a simulated internet host inside Packet Tracer.
