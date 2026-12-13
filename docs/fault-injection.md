# Fault injection: break the lab to practise

Start from the working lab (`configs/R1-working.txt`) each time. Apply **one** file, test from the clients, and try to solve it without reading the ticket report.

| Ticket | Apply this file to R1 | Test | Expected symptom |
|---|---|---|---|
| 01 | `configs/broken/ticket-01-R1-swapped.txt` | PC1 `ping 8.8.8.8` | Timeout, NAT hits = 0 |
| 02 | `configs/broken/ticket-02-R1-acl.txt` | PC1 `ping 8.8.8.8` | Timeout, ACL has no matches |
| 03 | `configs/broken/ticket-03-R1-no-overload.txt` | PC1 ping, then PC2 ping | PC1 works, PC2 fails |
| 04 | `configs/broken/ticket-04-R1-no-route.txt` | PC1 `ping 8.8.8.8` | "Destination host unreachable" from 192.168.1.1 |
| 05 | `configs/broken/ticket-05-R1-no-mail-static.txt` | INTERNET-USER `ping 203.0.113.25` | Timeout |

## Extra challenges (write your own ticket report)

- Set WEB's default gateway to 192.168.1.254. Internet users can't open the website, but PC1 can. Why?
- Remove `ip nat inside` from G0/0/1 only. What does `show ip nat statistics` show?
- Replace PAT with dynamic NAT using a pool of 3 addresses (203.0.113.30-32), without overload. How many PCs can be online together?
- Add an ACL on R1 G0/0/0 that allows only HTTP (TCP 80) to 203.0.113.20 from the internet. Test with ping and with the browser.

Save your answers as `tickets/ticket-06-<name>.md` in the same format.
