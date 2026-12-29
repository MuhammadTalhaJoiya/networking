# 14. OSI Model (Part 2): Each Layer in Detail

**Date:** 2026-12-29
**Source:** Section 1, Lecture 14

## Layer 7: Application
- Gives network services to the user's applications (not the app itself, e.g. Chrome).
- Protocols: HTTP/HTTPS, DNS, DHCP, FTP, SMTP, POP3, IMAP, Telnet, SSH.
- PDU: Data.

## Layer 6: Presentation
- Translates data between the application and the network.
- Jobs: data formatting, **encryption/decryption** (SSL/TLS), **compression**.
- Examples: JPEG, GIF, MP4, ASCII.

## Layer 5: Session
- Creates, manages and closes sessions (connections) between two hosts.
- Handles checkpoints and session recovery.
- Examples: NetBIOS, RPC, SQL sessions.

## Layer 4: Transport
- End-to-end communication between processes using **port numbers**.
- Segmentation of data and reassembly.
- **TCP:** connection-oriented, reliable, 3-way handshake, acknowledgements, retransmission, flow control. Used by HTTP, HTTPS, FTP, SSH, SMTP.
- **UDP:** connectionless, fast, no guarantee. Used by DNS, DHCP, VoIP, video streaming.
- PDU: Segment (TCP) / Datagram (UDP).

| | TCP | UDP |
|---|-----|-----|
| Connection | Yes | No |
| Reliability | Reliable | Not reliable |
| Speed | Slower | Faster |
| Header size | 20 bytes | 8 bytes |

## Layer 3: Network
- **Logical addressing** (IP) and **routing** between different networks.
- Chooses the best path to the destination.
- Device: **Router** (and Layer 3 switch).
- Protocols: IP, ICMP (ping), OSPF, EIGRP, BGP.
- PDU: Packet.

## Layer 2: Data Link
- **Physical addressing** (MAC) inside one network (LAN).
- Framing, error detection (FCS), access to the medium.
- Device: **Switch**, NIC, bridge.
- Two sublayers: **LLC** (upper) and **MAC** (lower).
- Protocols: Ethernet, PPP, HDLC, ARP works between L2 and L3.
- PDU: Frame.

## Layer 1: Physical
- Sends raw **bits** as electrical, light or radio signals.
- Cables, connectors, voltage levels, speed, pin layout.
- Devices: **Hub**, repeater, cables, NIC (port), access point radio.
- PDU: Bits.

## Summary table
| Layer | Name | PDU | Address/ID | Device |
|-------|------|-----|-----------|--------|
| 7 | Application | Data | - | - |
| 6 | Presentation | Data | - | - |
| 5 | Session | Data | - | - |
| 4 | Transport | Segment | Port number | Firewall (some) |
| 3 | Network | Packet | IP address | Router |
| 2 | Data Link | Frame | MAC address | Switch |
| 1 | Physical | Bits | - | Hub, cable |

## Example: opening a website
1. **L7:** browser sends an HTTP request.
2. **L6:** data is encrypted (TLS).
3. **L5:** session is set up.
4. **L4:** TCP segment, destination port 443, source port random.
5. **L3:** packet with source and destination IP.
6. **L2:** frame with source and next-hop MAC.
7. **L1:** bits go out on the cable/Wi-Fi.

The receiver does the same steps in reverse (de-encapsulation).

## Troubleshooting by layer
- L1: cable unplugged, link light off.
- L2: wrong VLAN, MAC/switch problem.
- L3: wrong IP, subnet mask or gateway; `ping` fails.
- L4: port blocked by firewall.
- L7: application/DNS problem.

## One-line summary
Each OSI layer has a specific job and PDU: L7-5 deal with data, L4 with ports and reliability (TCP/UDP), L3 with IP and routing, L2 with MAC and switching, L1 with raw bits.
