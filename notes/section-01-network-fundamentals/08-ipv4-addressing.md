# 08. Understanding IP Addressing: IPv4 in Detail

**Date:** 2026-12-16
**Source:** Section 1, Lecture 8

## What is an IPv4 address
- A **32-bit** logical (Layer 3) address, written in **dotted decimal**: four **octets** of 8 bits each, for example `192.168.1.10`.
- Each octet is 0 to 255 (binary `00000000` to `11111111`).
- It has two parts: the **network portion** (which network) and the **host portion** (which device in that network). The subnet mask tells where the split is.
- The IP can change with the network; the MAC address is fixed to the NIC (Layer 2).

## Classes
| Class | First octet | Leading bits | Default mask | Network / host octets |
|-------|-------------|--------------|--------------|-----------------------|
| A | 1 to 126 | 0 | 255.0.0.0 (/8) | N.H.H.H |
| B | 128 to 191 | 10 | 255.255.0.0 (/16) | N.N.H.H |
| C | 192 to 223 | 110 | 255.255.255.0 (/24) | N.N.N.H |
| D | 224 to 239 | 1110 | none | Multicast |
| E | 240 to 255 | 1111 | none | Experimental |

- `127.x.x.x` is reserved for **loopback** (`127.0.0.1` is localhost), so Class A stops at 126.
- Hosts per network = 2^h - 2 (h = host bits): Class A 16,777,214; Class B 65,534; Class C 254.

## Network ID, broadcast and usable hosts
- **Host bits all 0s** = network address (identifies the network). Not assignable.
- **Host bits all 1s** = broadcast address (reaches all hosts). Not assignable.
- Anything in between is a valid host.
- The rule applies to the **whole host portion**, not to each octet: a 0 or 255 in an octet can still be valid (for example `10.10.196.255` in Class A is a valid host).

Examples (default masks):
| Address | Class | Result |
|---------|-------|--------|
| 10.10.196.255 | A | Valid host (host part 10.196.255) |
| 1.0.0.0 | A | Network address, not valid |
| 202.10.3.255 | C | Broadcast address, not valid |
| 202.10.3.254 | C | Valid host (last usable) |

- In Class C the first three octets are the network portion; the second and third octets can be 0 to 255, as long as the first octet is 192 to 223.

## Special addresses
| Address | Meaning |
|---------|---------|
| 127.0.0.0/8 | Loopback (tests the local IP stack) |
| 169.254.0.0/16 | APIPA: self-assigned when DHCP fails |
| 255.255.255.255 | Limited broadcast |
| 224.0.0.0 and above | Multicast and experimental (Class D and E) |

## Why it matters
Two devices with the same network portion are in the same network and talk through a switch. Different network portions need a router.

## One-line summary
An IPv4 address is 32 bits split into a network part and a host part; the class (or mask) decides the split, and the all-0s and all-1s host values are reserved for the network and broadcast addresses.
