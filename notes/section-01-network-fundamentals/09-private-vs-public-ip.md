# 09. Difference between Private IP and Public IP Addresses

**Date:** 2026-12-17
**Source:** Section 1, Lecture 9

## Private IP
- Used **inside a LAN** (home, office, lab). Free to use; no registration needed.
- Not routable on the internet: internet routers drop them.
- The same private addresses can be reused by many different networks at the same time.
- Ranges (RFC 1918):

| Class | Range | CIDR | Addresses |
|-------|-------|------|-----------|
| A | 10.0.0.0 to 10.255.255.255 | 10.0.0.0/8 | 16,777,216 |
| B | 172.16.0.0 to 172.31.255.255 | 172.16.0.0/12 | 1,048,576 |
| C | 192.168.0.0 to 192.168.255.255 | 192.168.0.0/16 | 65,536 |

- Class B private is only `172.16` to `172.31`. Addresses like `172.15.x.x` or `172.32.x.x` are public.
- Examples: `10.254.255.254` (A), `172.20.199.254` (B), `192.168.2.1` (C).

## Public IP
- Used on the **internet (WAN)**. Must be unique worldwide.
- Assigned by the **ISP** (which gets blocks from a regional registry), so it is usually paid for as part of the internet service; static public IPs often cost extra.
- Any valid address outside the private and other reserved ranges is public. Examples: `8.8.8.8`, `202.10.3.25`, `198.168.2.1` (note: `198.168`, not `192.168`).

## How a private network reaches the internet
- A PC has a private IP (for example `192.168.1.10`); the router has a public IP on its WAN side.
- The router uses **NAT** to replace the private source address with its public address, and translates replies back.
- If the router's WAN IP differs from the IP shown by a "what is my IP" website, the ISP may be using **CGNAT** (many customers share one public IP).

## Other reserved ranges (not public, not RFC 1918 private)
- `127.0.0.0/8`: loopback.
- `169.254.0.0/16`: APIPA, self-assigned when DHCP fails.
- `224.0.0.0` and above: multicast and experimental.

## Comparison
| | Private IP | Public IP |
|---|-----------|-----------|
| Used in | LAN | Internet (WAN) |
| Cost | Free | Paid through the ISP |
| Unique | Only within its own network | Globally unique |
| Routable on the internet | No | Yes |
| Needs NAT to reach the internet | Yes | No |
| Assigned by | Network admin or DHCP | ISP |

## One-line summary
Private IPs are free and reusable inside a LAN, while public IPs are unique, come from the ISP, and are what the router uses (through NAT) to reach the internet.
