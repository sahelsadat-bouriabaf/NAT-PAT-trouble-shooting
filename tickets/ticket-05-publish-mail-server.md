# Ticket 05 - Publish the mail server on a fixed public IP

| Field | Value |
|---|---|
| Requested by | IT manager |
| Request | Make mail server 192.168.1.25 reachable from the internet at 203.0.113.25 |
| Priority | Medium (change request) |
| Solution | Static NAT |
| Status | Implemented and verified |

## 1. Confirm the starting point

```
C:\Internet-User> ping 203.0.113.25
Request timed out.
```

No mapping exists yet. PAT only creates translations for traffic that **starts inside**. A connection that starts on the internet needs a permanent mapping.

## 2. Choose the NAT type

| Option | Suitable? | Why |
|---|---|---|
| PAT | No | Only works for sessions started from inside |
| Dynamic NAT | No | The public address changes, so DNS/MX records can't point to it |
| **Static NAT** | **Yes** | Permanent one-to-one mapping to a fixed public IP |

## 3. Implement

```
R1# configure terminal
R1(config)# ip nat inside source static 192.168.1.25 203.0.113.25
R1(config)# end
```

## 4. Verify

```
C:\Internet-User> ping 203.0.113.25
Reply from 203.0.113.25: bytes=32 time=12ms

R1# show ip nat translations
Pro  Inside global      Inside local       Outside local     Outside global
---  203.0.113.20       192.168.1.20       ---               ---
---  203.0.113.25       192.168.1.25       ---               ---
icmp 203.0.113.25:1     192.168.1.25:1     198.51.100.7:1    198.51.100.7:1
```

Static entries (`---`) are always present, even without traffic. The `icmp` line is the live session from the internet user.

## Lesson

Servers that must be reachable from the internet need static NAT. In a real network I would also allow only the needed ports (e.g. SMTP 25) with an ACL or firewall, and publish the public IP in DNS (an MX record for mail).
