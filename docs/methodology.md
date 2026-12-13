# How I troubleshoot NAT

I check in this order. Each step rules out one common cause.

| Step | Command | What I look for | Ticket |
|---|---|---|---|
| 1 | `ping 8.8.8.8` from the client | Timeout, or "Destination host unreachable" from the gateway? | all |
| 2 | `show ip nat statistics` | Inside/outside on the correct interfaces? Are hits above 0? | 01 |
| 3 | `show access-lists` | Does the NAT ACL match the real inside subnet? Does it have matches? | 02 |
| 4 | `show running-config \| include ip nat` | Correct pool/interface? Is `overload` present? | 03 |
| 5 | `show ip route` | Is there a default route (gateway of last resort)? | 04 |
| 6 | `show ip nat translations` | Are entries being created for the test traffic? | all |

## Reading the symptoms

| Symptom | Most likely cause |
|---|---|
| Client gets "Destination host unreachable" **from its gateway** | Missing route on the router (not a NAT problem) |
| Timeout, `Hits: 0` in statistics | Inside/outside swapped, or ACL doesn't match |
| Timeout, hits increasing, entries exist | Problem beyond R1 (ISP, remote server) or return path |
| First host works, others fail | Dynamic NAT without `overload`, pool exhausted |
| Internet users can't reach an internal server | No static NAT, or the server's default gateway is wrong |

## Useful extras

- `clear ip nat translation *` removes dynamic entries, which is needed before changing a NAT rule that's in use.
- `debug ip nat` shows every translation live. Use it only in the lab, and stop it with `undebug all`.
- Test from the client **and** confirm in the translation table. A ping that works without NAT entries means traffic isn't taking the path you think.

## Ticket workflow

Define the problem → gather facts (client first) → form a hypothesis → test it with `show` commands → fix one thing → verify from the client → document the ticket.
