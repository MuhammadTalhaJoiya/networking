# 12. Subnetting Part 3: VLSM with Examples

**Date:** 2026-12-26
**Source:** Section 1, Lecture 12

## What is VLSM
**Variable Length Subnet Mask**: one network is divided into subnets of **different sizes**, each with the mask that fits its host requirement. It wastes far fewer addresses than FLSM, where every subnet has the same size.

## Steps
1. List every subnet and the hosts it needs (include router-to-router links, which need 2).
2. Sort the list **largest to smallest**.
3. For each subnet pick the smallest mask that fits: hosts needed <= 2^h - 2.
4. Allocate in order, starting at the first free address. The next subnet starts right after the previous broadcast address.
5. Check that no subnets overlap.

## Mask sizes
| Prefix | Block size | Usable hosts |
|--------|-----------|--------------|
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

## Example 1: 192.168.1.0/24
Needs: Sales 100 hosts, HR 50, IT 25, one WAN link (2).

| Subnet | Needs | Prefix | Network | Usable hosts | Broadcast |
|--------|-------|--------|---------|--------------|-----------|
| Sales | 100 | /25 | 192.168.1.0 | .1 to .126 | 192.168.1.127 |
| HR | 50 | /26 | 192.168.1.128 | .129 to .190 | 192.168.1.191 |
| IT | 25 | /27 | 192.168.1.192 | .193 to .222 | 192.168.1.223 |
| WAN | 2 | /30 | 192.168.1.224 | .225 to .226 | 192.168.1.227 |

`192.168.1.228` to `.255` is left free for later.

## Example 2: 192.168.10.0/24
Needs: A 60 hosts, B 28, C 10, two WAN links (2 each).

| Subnet | Needs | Prefix | Network | Usable hosts | Broadcast |
|--------|-------|--------|---------|--------------|-----------|
| A | 60 | /26 | 192.168.10.0 | .1 to .62 | 192.168.10.63 |
| B | 28 | /27 | 192.168.10.64 | .65 to .94 | 192.168.10.95 |
| C | 10 | /28 | 192.168.10.96 | .97 to .110 | 192.168.10.111 |
| WAN 1 | 2 | /30 | 192.168.10.112 | .113 to .114 | 192.168.10.115 |
| WAN 2 | 2 | /30 | 192.168.10.116 | .117 to .118 | 192.168.10.119 |

## Example from my Packet Tracer lab (three routers in a triangle)
- LANs from `192.168.1.0/24`, largest first: `192.168.1.0/26`, `192.168.1.64/27`, `192.168.1.96/28`.
- Router-to-router links as `/30`s from `10.0.0.0`: `10.0.0.0/30`, `10.0.0.4/30`, `10.0.0.8/30`.

## FLSM vs VLSM
| | FLSM | VLSM |
|---|------|------|
| Subnet sizes | All equal | Different |
| Address waste | High | Low |
| Planning | Simple | Needs largest-first planning |
| Routing protocol support | Any | Needs classless routing (static, RIPv2, OSPF, EIGRP) |

## Points to remember
- Allocate the **largest subnet first**, otherwise subnets can overlap or run out of room.
- Use `/30` for point-to-point router links (2 usable hosts). In a `/30` block, the usable hosts are the two middle addresses, for example `.1` and `.2` in `10.0.0.0/30`; `.0` and `.3` are network and broadcast.
- The network and broadcast rule applies to each subnet separately, not to the whole major network.

## One-line summary
VLSM gives each subnet only the size it needs by allocating from the largest requirement to the smallest, which saves addresses compared with FLSM.
