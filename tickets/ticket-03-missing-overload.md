# Ticket 03 - Only one PC can use the internet at a time

| Field | Value |
|---|---|
| Reported by | User of PC2 |
| Symptom | "PC1 browses fine, but PC2 has no internet" |
| Priority | Medium |
| Root cause | Dynamic NAT with a pool of one public address and no `overload` |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\PC1> ping 8.8.8.8      -> replies
C:\PC2> ping 8.8.8.8      -> Request timed out.
```

## 2. Check the NAT configuration

```
R1# show running-config | include ip nat
ip nat pool PUB 203.0.113.30 203.0.113.30 netmask 255.255.255.0
ip nat inside source list 1 pool PUB
 ip nat outside
 ip nat inside
```

The pool holds **one** public address, and there's no `overload` keyword. Dynamic NAT maps one inside host to one public address. While PC1's translation exists, no address is left for PC2.

```
R1# show ip nat statistics
...
Misses: 6
Expired translations: 0
```

PC2's attempts appear as misses: the router could not allocate an address.

## 3. Fix

IOS doesn't allow changing a NAT rule while translations created by it are in use, so clear them first:

```
R1# clear ip nat translation *
R1# configure terminal
R1(config)# no ip nat inside source list 1 pool PUB
R1(config)# ip nat inside source list 1 pool PUB overload
R1(config)# end
```

## 4. Verify

```
C:\PC1> ping 8.8.8.8   -> replies
C:\PC2> ping 8.8.8.8   -> replies

R1# show ip nat translations
Pro  Inside global      Inside local      Outside local  Outside global
icmp 203.0.113.30:1     192.168.1.10:1    8.8.8.8:1      8.8.8.8:1
icmp 203.0.113.30:2     192.168.1.11:1    8.8.8.8:1      8.8.8.8:2
```

Both PCs now share 203.0.113.30, separated by different port numbers. That's PAT.

## Lesson

`overload` is the keyword that turns NAT into PAT. Without it, the number of hosts that can be online at the same time equals the number of public addresses in the pool.
