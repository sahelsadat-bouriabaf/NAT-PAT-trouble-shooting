# Ticket 02 - No internet after the LAN was renumbered

| Field | Value |
|---|---|
| Reported by | All users |
| Symptom | "No internet since the network was moved to 192.168.1.0/24" |
| Priority | High |
| Root cause | The NAT ACL still permits the old subnet (192.168.2.0/24) |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\PC1> ping 8.8.8.8
Request timed out.
```

## 2. Check the NAT interfaces

```
R1# show ip nat statistics
Outside interfaces:
  GigabitEthernet0/0/0
Inside interfaces:
  GigabitEthernet0/0/1
Hits: 0  Misses: 0
```

The interfaces are correct, but there are still **0 hits**. The router sees the traffic but doesn't select it for translation.

## 3. Check who is allowed to be translated

```
R1# show access-lists
Standard IP access list 1
    10 permit 192.168.2.0, wildcard bits 0.0.0.255
```

The ACL permits **192.168.2.0/24**, but the PCs are now in **192.168.1.0/24**. The ACL has no matches, so nothing is translated.

## 4. Fix

```
R1# configure terminal
R1(config)# no access-list 1
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# end
```

## 5. Verify

```
C:\PC1> ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time=21ms TTL=117

R1# show access-lists
Standard IP access list 1
    10 permit 192.168.1.0, wildcard bits 0.0.0.255 (4 matches)
```

## Lesson

In NAT, the ACL is not a security filter. It selects **which inside addresses are translated**. After any re-addressing, check every ACL that refers to the old subnet. The match counters in `show access-lists` prove whether traffic hits the rule.
