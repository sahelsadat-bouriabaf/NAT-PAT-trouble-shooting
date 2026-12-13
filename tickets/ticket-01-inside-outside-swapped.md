# Ticket 01 - No internet for anyone after NAT was configured

| Field | Value |
|---|---|
| Reported by | All users, LAN 192.168.1.0/24 |
| Symptom | "No internet since yesterday's change" |
| Priority | High |
| Root cause | `ip nat inside` and `ip nat outside` applied to the wrong interfaces |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\PC1> ping 8.8.8.8
Request timed out.
Request timed out.
```

## 2. Check the NAT interfaces first

```
R1# show ip nat statistics
Total active translations: 0
Outside interfaces:
  GigabitEthernet0/0/1
Inside interfaces:
  GigabitEthernet0/0/0
Hits: 0  Misses: 0
```

G0/0/0 connects to the ISP, so it must be **outside**. G0/0/1 connects to the LAN, so it must be **inside**. They are reversed. With 0 hits, no packet has been translated: packets leave R1 with their private source address, and the ISP drops the replies because it has no route to 192.168.1.0/24.

## 3. Fix

```
R1# configure terminal
R1(config)# interface g0/0/0
R1(config-if)# no ip nat inside
R1(config-if)# ip nat outside
R1(config-if)# interface g0/0/1
R1(config-if)# no ip nat outside
R1(config-if)# ip nat inside
R1(config-if)# end
```

## 4. Verify

```
C:\PC1> ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time=21ms TTL=117

R1# show ip nat translations
Pro  Inside global     Inside local      Outside local   Outside global
icmp 203.0.113.5:1     192.168.1.10:1    8.8.8.8:1       8.8.8.8:1

R1# show ip nat statistics
Outside interfaces:
  GigabitEthernet0/0/0
Inside interfaces:
  GigabitEthernet0/0/1
Hits: 4  Misses: 1
```

## Lesson

`show ip nat statistics` is my first NAT command. It shows in one screen whether the inside/outside roles are correct and whether anything is being translated at all.
