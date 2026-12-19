# 10. Subnetting in Detail (Part 1)

**Date:** 2026-12-20
**Source:** Section 1, Lecture 10

## What is subnetting
Dividing one large network into smaller networks (**subnets**) by borrowing bits from the host portion and using them as extra network bits.

## Why subnet
- Less broadcast traffic: each subnet is its own broadcast domain.
- Better security and control: departments or sites can be separated.
- Less wasted address space: give each network only what it needs.
- Easier management and troubleshooting.

## Subnet mask
- A 32-bit value: **1s mark the network (and subnet) bits, 0s mark the host bits**.
- Network ID = IP address AND subnet mask (bitwise).
- **CIDR notation** writes the number of 1s: `255.255.255.0` is `/24`.

Default masks: Class A `/8`, Class B `/16`, Class C `/24`.

## Borrowing host bits
Subnetting turns some host bits into subnet bits.
- `n` = bits borrowed, `h` = host bits left.
- Number of subnets = **2^n**
- Usable hosts per subnet = **2^h - 2** (all-0s host = network address, all-1s host = broadcast address)

## Mask values in the interesting octet
| Prefix (last octet) | Mask | Block size | Usable hosts |
|---------------------|------|------------|--------------|
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

Block size = 256 - mask value in that octet. Subnets start at 0 and go up in steps of the block size.

## Example: 192.168.1.0/24 split into /26
- Borrowed 2 bits: 2^2 = **4 subnets**; host bits left = 6, so 2^6 - 2 = **62 hosts** per subnet; mask `255.255.255.192`.

| Subnet | Network | Usable hosts | Broadcast |
|--------|---------|--------------|-----------|
| 1 | 192.168.1.0 | .1 to .62 | 192.168.1.63 |
| 2 | 192.168.1.64 | .65 to .126 | 192.168.1.127 |
| 3 | 192.168.1.128 | .129 to .190 | 192.168.1.191 |
| 4 | 192.168.1.192 | .193 to .254 | 192.168.1.255 |

Here the network and broadcast addresses are not always `.0` and `.255`: they are the first and last address of each block, so `.64` and `.127` are network and broadcast addresses in this example.

## Steps to subnet
1. Decide how many subnets or how many hosts per subnet you need.
2. Find the bits to borrow (2^n subnets) or keep (2^h - 2 hosts).
3. Write the new mask.
4. Calculate the block size and list the subnets (network, hosts, broadcast).

## One-line summary
Subnetting borrows host bits to create more, smaller networks: more borrowed bits mean more subnets but fewer hosts in each.
