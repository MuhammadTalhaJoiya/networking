# 12. VLSM (Variable Length Subnet Mask)

**Date:** 2026-12-24
**Source:** Section 1, Lecture 12

## What is VLSM
**Variable Length Subnet Mask**: one network is divided into subnets of **different sizes**, each with its own mask, so every subnet gets only as many addresses as it needs.

## Why it is needed
- FLSM gives every subnet the same size, so small subnets waste addresses (for example a router link needs only 2 hosts but gets 30 or 254).
- VLSM saves addresses by matching each subnet to its real host requirement.

## Method
1. List every subnet and the number of hosts it needs (router links need 2).
2. Sort them from **largest to smallest**.
3. For each one, find the smallest block that fits: usable hosts = 2^h - 2.
4. Allocate the subnets one after another. Each subnet starts where the previous one ended.
5. Check that no two subnets overlap.

## Block size and mask reference
| Prefix | Mask | Block size | Usable hosts |
|--------|------|------------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

## Example: 192.168.10.0/24
Requirements: LAN A needs 50 hosts, LAN B needs 25, LAN C needs 10, and there are 3 router-to-router links.

| Subnet | Hosts needed | Block | Network | Usable range | Broadcast |
|--------|--------------|-------|---------|--------------|-----------|
| LAN A | 50 | /26 (64) | 192.168.10.0 | .1 to .62 | .63 |
| LAN B | 25 | /27 (32) | 192.168.10.64 | .65 to .94 | .95 |
| LAN C | 10 | /28 (16) | 192.168.10.96 | .97 to .110 | .111 |
| Link 1 | 2 | /30 (4) | 192.168.10.112 | .113 to .114 | .115 |
| Link 2 | 2 | /30 (4) | 192.168.10.116 | .117 to .118 | .119 |
| Link 3 | 2 | /30 (4) | 192.168.10.120 | .121 to .122 | .123 |

Addresses from 192.168.10.124 onward are still free for future subnets.

## Points to remember
- Always allocate the **largest subnet first**, so the blocks stay aligned and do not overlap.
- Router-to-router links use **/30**: 2 usable hosts, and the network and broadcast addresses cannot be given to interfaces.
- Each subnet is a separate network, so routers need routes (static or dynamic) between them, and PCs need the router interface IP as the default gateway.
- VLSM needs a **classless** routing protocol or static routes, because the masks differ inside one network.

## One-line summary
VLSM splits one network into different-sized subnets, largest first, so each subnet gets just enough addresses and nothing is wasted.
