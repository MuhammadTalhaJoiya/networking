# 13. What is the OSI Model (Part 1)

**Date:** 2026-12-28
**Source:** Section 1, Lecture 13

## What is OSI
**OSI** (Open Systems Interconnection) is a **reference model** made by ISO. It splits network communication into **7 layers**, so that devices and software from different vendors can work together. Each layer has one job and talks only to the layer above and below it.

## Why we need it
- Standard language for networking: "this is a Layer 2 problem".
- Easier troubleshooting: check layer by layer.
- Vendors can build products for one layer without changing the others.
- Easier to learn and teach.

## The 7 layers (top to bottom)
| # | Layer | Job | Data unit (PDU) | Examples |
|---|-------|-----|-----------------|----------|
| 7 | Application | Interface for user apps/network services | Data | HTTP, HTTPS, DNS, FTP, SMTP |
| 6 | Presentation | Format, encryption, compression | Data | SSL/TLS, JPEG, ASCII |
| 5 | Session | Start, manage and end sessions | Data | NetBIOS, RPC |
| 4 | Transport | End-to-end delivery, ports, reliability | Segment | TCP, UDP |
| 3 | Network | Logical addressing and routing | Packet | IP, ICMP, Router |
| 2 | Data Link | MAC addressing, framing, error detection | Frame | Ethernet, Switch, NIC |
| 1 | Physical | Bits on the medium (signals) | Bits | Cables, Hub, Wi-Fi radio |

## Memory trick
- Top to bottom: **All People Seem To Need Data Processing**
- Bottom to top: **Please Do Not Throw Sausage Pizza Away**

## Upper vs lower layers
- **Layers 7, 6, 5** (upper / host layers): deal with the application and data.
- **Layers 4, 3, 2, 1** (lower layers): deal with data transport. Layer 4 is the border.

## Encapsulation and de-encapsulation
- **Sender:** data goes **down** from Layer 7 to 1. Each layer adds its own header (encapsulation): Data -> Segment -> Packet -> Frame -> Bits.
- **Receiver:** bits go **up** from Layer 1 to 7. Each layer removes its header (de-encapsulation).

## Devices and layers
| Device | Layer |
|--------|-------|
| Hub, cable, repeater | 1 |
| Switch, NIC (MAC address) | 2 |
| Router (IP address) | 3 |
| Firewall | 3 to 7 (depends on type) |

## OSI vs TCP/IP
OSI is a theory/reference model with 7 layers. TCP/IP is what is actually used on the internet and has 4 layers (Application, Transport, Internet, Network Access). Layers 5, 6, 7 of OSI together are the TCP/IP Application layer; Layers 1 and 2 are the Network Access layer.

## One-line summary
OSI divides communication into 7 layers (Physical to Application); data is encapsulated on the way down at the sender and de-encapsulated on the way up at the receiver. Part 2 covers each layer in detail.
