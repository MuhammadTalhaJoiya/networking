# 16. ARP Packet Flow: How ARP Works

**Date:** 2027-01-01
**Source:** Section 1, Lecture 16

## What is ARP
**ARP (Address Resolution Protocol)** finds the **MAC address** of a device when only its **IP address** is known. It works between Layer 2 and Layer 3 inside one LAN.

**Why needed:** IP is used to find the destination network, but the frame on the wire needs a destination **MAC**. ARP connects the two.

## ARP messages
| Message | Type | Destination MAC | Meaning |
|---------|------|-----------------|---------|
| ARP Request | Broadcast | `FF:FF:FF:FF:FF:FF` | "Who has IP x.x.x.x? Tell me your MAC." |
| ARP Reply | Unicast | Requester's MAC | "IP x.x.x.x is at MAC aa:bb:cc:..." |

## Flow: PC1 to PC2 in the same network
PC1 `192.168.1.10`, PC2 `192.168.1.20`, both connected to one switch.

1. PC1 wants to send data to `192.168.1.20`. It checks the destination is in **its own network**.
2. PC1 looks in its **ARP cache** (`arp -a`). No entry is found.
3. PC1 sends an **ARP Request** (broadcast) to everyone: "Who has 192.168.1.20?"
4. The **switch floods** the broadcast out of all ports (and learns PC1's MAC from the source).
5. Every device receives it. Only **PC2** matches the IP and answers; the others ignore it.
6. PC2 sends an **ARP Reply** (unicast) to PC1 with its MAC. PC2 also saves PC1's IP-MAC in its own cache.
7. PC1 saves PC2's MAC in its **ARP cache**.
8. PC1 now builds the frame with the destination MAC and sends the data.

## Flow: PC to a different network
PC1 `192.168.1.10` wants to reach `8.8.8.8` (or `192.168.2.10`).
- The destination is **not** in the local network, so PC1 ARPs for its **default gateway's IP**, not the remote host.
- The frame has: destination IP = remote host, destination MAC = **gateway (router) MAC**.
- The router then ARPs again on the next network for the next hop or the final host.

## ARP cache
- A table of IP to MAC mappings kept in memory. Entries expire after a few minutes.
- Windows: `arp -a`. Cisco: `show arp` / `show ip arp`. Linux: `ip neigh`.

## Related
- **Gratuitous ARP:** a device announces its own IP-MAC (used to detect duplicate IPs and update caches).
- **Proxy ARP:** a router answers ARP on behalf of a host in another network.
- **ARP spoofing:** an attacker sends fake ARP replies to redirect traffic (man-in-the-middle). Defence: Dynamic ARP Inspection.
- IPv6 uses **NDP** instead of ARP.

## Packet Tracer check
1. Ping between two PCs for the first time. The first reply can time out (ARP is being resolved), and the next ones succeed.
2. Run `arp -a` on the PC to see the new entry.
3. In **Simulation mode**, filter on ARP and watch the request (broadcast) and reply (unicast).

## One-line summary
ARP converts a known IP into a MAC: a broadcast request goes to the whole LAN, the owner replies with a unicast, and the result is cached; for other networks the PC ARPs for its default gateway.
