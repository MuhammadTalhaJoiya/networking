# 03. Types of Network Devices: Part 1 (Hub, Switch)

**Date:** 2026-12-09
**Source:** Section 1, Lecture 3

## Hub
- A basic Layer 1 (physical) device with multiple ports.
- It does not read MAC or IP addresses. Whatever arrives on one port is copied to all other ports.
- All devices on a hub share one **collision domain** and one **broadcast domain**.
- Works in **half duplex**, so CSMA/CD is needed to handle collisions.
- Drawbacks: wasted bandwidth, more collisions as devices increase, no security (every device sees all traffic).
- Rarely used today.

## Switch
- A Layer 2 (data link) device that forwards frames using **MAC addresses**.
- Builds a **MAC address table** by learning the **source MAC** of each incoming frame and the port it arrived on.
- Uses the **destination MAC** to forward the frame only to the correct port.
- Each port is its own collision domain, and full duplex removes collisions.
- All ports are in one broadcast domain (unless VLANs are used).

### How a switch forwards a frame
| Case | Action |
|------|--------|
| Destination MAC is known | Forward only out of that port (unicast) |
| Destination MAC is unknown | Flood out of all ports except the incoming one |
| Broadcast / multicast | Flood to all ports (multicast may be limited by IGMP snooping) |
| Destination is on the same port it came from | Drop (filter) |

## Hub vs Switch
| | Hub | Switch |
|---|-----|--------|
| OSI layer | 1 (physical) | 2 (data link) |
| Forwards by | Copying to all ports | MAC address table |
| Collision domains | One for all ports | One per port |
| Broadcast domains | One | One (more with VLANs) |
| Duplex | Half | Full (usually) |
| Efficiency and security | Low | High |

## One-line summary
A hub blindly repeats data to every port, while a switch learns MAC addresses and sends frames only where they need to go, which is why switches replaced hubs.
