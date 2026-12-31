# 15. Packet Flow, Port Numbers, TTL

**Date:** 2026-12-31
**Source:** Section 1, Lecture 15

## 1. Packet flow (PC to PC in different networks)
Example: PC1 (192.168.1.10) sends to PC2 (192.168.2.10) through Router R1.

1. PC1 compares the destination IP with its own network. It is **different**, so the packet must go to the **default gateway** (R1).
2. PC1 needs the gateway's MAC address (found with **ARP**).
3. PC1 builds the packet: source IP = PC1, destination IP = PC2.
4. PC1 builds the frame: source MAC = PC1, destination MAC = **router's MAC**.
5. The switch forwards the frame using its MAC table.
6. The router removes the frame, reads the destination IP, checks its **routing table**, and picks the exit interface.
7. The router builds a **new frame**: source MAC = router's exit interface, destination MAC = PC2 (or the next hop).
8. PC2 receives the frame, removes the headers and passes the data up.

**Key point:** the **IP addresses stay the same** from end to end, but the **MAC addresses change at every hop**.

| Field | Changes at router? |
|-------|-------------------|
| Source/destination IP | No |
| Source/destination MAC | Yes |
| TTL | Yes (reduced by 1) |

## 2. Port numbers
- A port is a **16-bit number (0 to 65535)** at Layer 4. The IP address finds the device, the **port finds the application** on it.
- A connection is identified by source IP:port and destination IP:port (a **socket**).

| Range | Name | Use |
|-------|------|-----|
| 0 to 1023 | Well-known ports | Standard services |
| 1024 to 49151 | Registered ports | Applications |
| 49152 to 65535 | Dynamic/ephemeral ports | Client source ports (random) |

### Common ports
| Port | Protocol | Transport |
|------|----------|-----------|
| 20/21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP (and TCP) |
| 67/68 | DHCP | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 161/162 | SNMP | UDP |
| 443 | HTTPS | TCP |

When a PC opens a website, the destination port is **443** and the source port is a **random** high port (for example 51234). This is how many browser tabs share one IP.

## 3. TTL (Time To Live)
- A field in the **IP header** (8 bits, value 0 to 255) that limits how long a packet can live.
- Every **router decrements TTL by 1**. When it reaches **0**, the router **drops** the packet and sends an ICMP "Time Exceeded" message to the sender.
- Purpose: stop packets from looping forever when there is a routing loop.
- Common starting values: Windows 128, Linux/macOS 64, Cisco routers 255.

### TTL and ping
- `ping` shows `TTL=` in the reply. Starting TTL minus the reply TTL gives roughly the number of routers crossed. Example: Windows PC replies with TTL 128; if you see 126, the packet passed 2 routers.
- `tracert` (Windows) / `traceroute` (Linux) sends packets with TTL 1, 2, 3 ... to find every router on the path.

## One-line summary
IP stays the same and MAC changes at each hop as a packet crosses routers; ports identify the application at Layer 4; TTL drops by 1 at each router and kills looping packets at 0.
