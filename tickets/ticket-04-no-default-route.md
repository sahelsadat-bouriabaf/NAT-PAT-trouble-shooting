# Ticket 04 - NAT configuration is correct, but no internet

| Field | Value |
|---|---|
| Reported by | All users |
| Symptom | "No internet. NAT config looks perfect." |
| Priority | High |
| Root cause | No default route from R1 to the ISP |
| Status | Resolved and verified |

## 1. Confirm the symptom, and read the error carefully

```
C:\PC1> ping 8.8.8.8
Reply from 192.168.1.1: Destination host unreachable.
```

This isn't a timeout. **R1 itself** (192.168.1.1) answers that the destination is unreachable. The router has no route for 8.8.8.8, so the problem is routing, not NAT.

## 2. Check the routing table

```
R1# show ip route
Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, GigabitEthernet0/0/1
C    203.0.113.0/24 is directly connected, GigabitEthernet0/0/0
```

There's no `0.0.0.0/0` route, so R1 doesn't know where to send traffic for the internet.

## 3. Fix

```
R1# configure terminal
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
R1(config)# end
```

## 4. Verify

```
R1# show ip route
Gateway of last resort is 203.0.113.1 to network 0.0.0.0
S*   0.0.0.0/0 [1/0] via 203.0.113.1

C:\PC1> ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time=21ms TTL=117
```

## Lesson

NAT only rewrites addresses. Routing still decides where packets go. "Destination host unreachable" from the gateway means "check the routing table first".
