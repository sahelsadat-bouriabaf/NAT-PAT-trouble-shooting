# End device settings (Desktop > IP Configuration, static)

| Device | IP address | Mask | Default gateway | Notes |
|---|---|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | Office user (PAT) |
| PC2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | Office user (PAT) |
| WEB | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 | Server-PT, HTTP service on, static NAT 203.0.113.20 |
| MAIL | 192.168.1.25 | 255.255.255.0 | 192.168.1.1 | Server-PT, EMAIL service on, static NAT 203.0.113.25 |
| SRV-INTERNET | 8.8.8.8 | 255.255.255.0 | 8.8.8.1 | Server-PT, HTTP service on |
| INTERNET-USER | 198.51.100.7 | 255.255.255.0 | 198.51.100.1 | PC-PT, simulates a customer on the internet |

Servers inside the LAN **must** have 192.168.1.1 as their gateway, otherwise replies to internet users never return through R1 and are never translated back.
