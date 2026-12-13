# Build guide (Cisco Packet Tracer)

Estimated time: 45-60 minutes.

## 1. Place the devices

| Device | Packet Tracer model |
|---|---|
| R1, ISP | ISR 4331 (GigabitEthernet0/0/0 - 0/0/2) |
| SW1 | 2960 switch |
| PC1, PC2, INTERNET-USER | PC-PT |
| WEB, MAIL, SRV-INTERNET | Server-PT |

## 2. Cable them (copper straight-through)

| From | To |
|---|---|
| R1 G0/0/1 | SW1 G0/1 |
| PC1, PC2, WEB, MAIL | SW1 Fa0/1, Fa0/2, Fa0/20, Fa0/25 |
| R1 G0/0/0 | ISP G0/0/0 |
| ISP G0/0/1 | SRV-INTERNET FastEthernet0 |
| ISP G0/0/2 | INTERNET-USER FastEthernet0 |

## 3. Configure

1. Paste `configs/ISP.txt` into ISP.
2. Paste `configs/R1-working.txt` into R1.
3. Set the end devices as in `configs/end-devices.md`. Turn on HTTP on WEB and SRV-INTERNET.

## 4. Test plan

| # | Test | Expected result | Screenshot |
|---|---|---|---|
| 1 | PC1 `ping 8.8.8.8` | Replies | `01-pc1-ping.png` |
| 2 | PC2 `ping 8.8.8.8` | Replies | `02-pc2-ping.png` |
| 3 | R1 `show ip nat translations` | Two icmp entries, both inside global 203.0.113.5, different ports | `03-pat-table.png` |
| 4 | PC1 browser `http://8.8.8.8` | Server page opens | `04-pc1-browser.png` |
| 5 | INTERNET-USER browser `http://203.0.113.20` | WEB server page opens | `05-static-web.png` |
| 6 | INTERNET-USER `ping 203.0.113.25` | Replies (MAIL) | `06-static-mail.png` |
| 7 | R1 `show ip nat statistics` | Inside G0/0/1, outside G0/0/0, hits > 0 | `07-nat-stats.png` |
| 8 | Simulation mode, filter ICMP, PC1 ping 8.8.8.8 | Source IP changes from 192.168.1.10 to 203.0.113.5 at R1 | `08-simulation.png` |
| 9 | ISP `show ip route` | No route to 192.168.1.0/24 (proves NAT is required) | `09-isp-routes.png` |

Save screenshots in `/screenshots` using these names.

## 5. Then break it

Follow `docs/fault-injection.md` and solve each ticket before reading its report.
