# 11. Subnetting Part 2: FLSM (Class A, B and C)

**Date:** 2026-12-21
**Source:** Section 1, Lecture 11

## What is FLSM
**Fixed Length Subnet Mask**: the network is divided into subnets that all use the **same mask**, so every subnet has the same size and the same number of hosts.

## Method
1. Find the bits to borrow: subnets needed <= 2^n.
2. Check the hosts left: 2^h - 2 must cover the hosts needed in each subnet.
3. New prefix = default prefix + n. Write the new mask.
4. Block size = 256 - mask value in the interesting octet.
5. List each subnet: network address, first host, last host, broadcast.

## Class C example: 192.168.1.0/24 into 8 subnets
- Borrow 3 bits: 2^3 = 8 subnets. Prefix `/27`, mask `255.255.255.224`, block size 32.
- Host bits left = 5: 2^5 - 2 = 30 hosts per subnet.

| Subnet | Network | Usable hosts | Broadcast |
|--------|---------|--------------|-----------|
| 1 | 192.168.1.0 | .1 to .30 | 192.168.1.31 |
| 2 | 192.168.1.32 | .33 to .62 | 192.168.1.63 |
| 3 | 192.168.1.64 | .65 to .94 | 192.168.1.95 |
| ... | | | |
| 8 | 192.168.1.224 | .225 to .254 | 192.168.1.255 |

Subnets 4 to 7 start at .96, .128, .160 and .192.

## Class B example: 172.16.0.0/16 into 4 subnets
- Borrow 2 bits: 4 subnets. Prefix `/18`, mask `255.255.192.0`, block size 64 in the **third octet**.
- Host bits left = 14: 2^14 - 2 = 16,382 hosts per subnet.

| Subnet | Network | Usable hosts | Broadcast |
|--------|---------|--------------|-----------|
| 1 | 172.16.0.0 | 172.16.0.1 to 172.16.63.254 | 172.16.63.255 |
| 2 | 172.16.64.0 | 172.16.64.1 to 172.16.127.254 | 172.16.127.255 |
| 3 | 172.16.128.0 | 172.16.128.1 to 172.16.191.254 | 172.16.191.255 |
| 4 | 172.16.192.0 | 172.16.192.1 to 172.16.255.254 | 172.16.255.255 |

## Class A example: 10.0.0.0/8 into 4 subnets
- Borrow 2 bits: 4 subnets. Prefix `/10`, mask `255.192.0.0`, block size 64 in the **second octet**.
- Host bits left = 22: 2^22 - 2 = 4,194,302 hosts per subnet.

| Subnet | Network | Broadcast |
|--------|---------|-----------|
| 1 | 10.0.0.0 | 10.63.255.255 |
| 2 | 10.64.0.0 | 10.127.255.255 |
| 3 | 10.128.0.0 | 10.191.255.255 |
| 4 | 10.192.0.0 | 10.255.255.255 |

## Points to remember
- The "interesting octet" depends on the class: the 4th octet for Class C, the 3rd for Class B (or 4th if the prefix goes past /24), the 2nd for Class A.
- In each subnet the first address is the network address and the last is the broadcast address, so they cannot be given to hosts.
- Same mask everywhere is simple, but it wastes addresses when subnets need different numbers of hosts. That is the reason for **VLSM** (next lecture).

## One-line summary
FLSM splits a network into equal subnets using one mask: borrow n bits for 2^n subnets, and what is left gives 2^h - 2 hosts per subnet.
