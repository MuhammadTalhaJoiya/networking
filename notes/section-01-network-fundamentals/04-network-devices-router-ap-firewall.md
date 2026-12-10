# 04. Types of Network Devices: Part 2 (Router, Access Point, Firewall)

**Date:** 2026-12-10
**Source:** Section 1, Lecture 4

## Router
- A Layer 3 (network) device that connects **different networks**, for example a LAN to another LAN or to the internet.
- Forwards **packets** using **IP addresses** and a **routing table**.
- Each interface is its own **broadcast domain**; routers do not forward broadcasts by default.
- Routes come from directly connected networks, static routes, or dynamic routing protocols (OSPF, EIGRP, BGP).
- Often also does NAT, DHCP and ACLs. A home "router" is usually a router, switch, access point and firewall in one box.

## Access Point (AP)
- Connects wireless clients (Wi-Fi, 802.11) to the wired network by converting 802.11 frames to 802.3 Ethernet frames.
- Plugs into a switch port. It does not route.
- Broadcasts an **SSID** and handles wireless security (WPA2/WPA3), channel and band (2.4 / 5 / 6 GHz).
- Wireless is a shared, half-duplex medium and uses CSMA/CA (not CSMA/CD).
- Enterprises use **lightweight APs** managed by a **Wireless LAN Controller (WLC)** over CAPWAP; small setups use **autonomous APs**.

## Firewall
- A security device that **allows or blocks traffic** based on rules, usually between trust zones: inside (trusted), outside (untrusted) and DMZ (public servers).
- Types:
  - **Packet filter (stateless):** checks IP, port and protocol only.
  - **Stateful:** tracks connection state and allows return traffic automatically.
  - **Next-Generation Firewall (NGFW):** adds application awareness, IPS, URL filtering and malware inspection.
- Can be hardware or software.

## Comparison
| Device | OSI layer | Forwards using | Collision domains | Broadcast domains |
|--------|-----------|----------------|-------------------|-------------------|
| Hub | 1 | Nothing (repeats bits) | One for all ports | One |
| Switch | 2 | MAC address | One per port | One (more with VLANs) |
| Router | 3 | IP address | One per interface | One per interface |
| Access point | 2 (wireless) | MAC address (802.11) | Shared medium | Bridges into the wired VLAN |
| Firewall | 3 to 7 | Rules, state, application | n/a | Depends on its interfaces |

## How they fit together
Wi-Fi clients connect to the **AP**, which plugs into a **switch**. The switch connects PCs, servers and the AP in the LAN. The **router** sends traffic to other networks and the internet, and the **firewall** inspects what goes in and out.

## One-line summary
A router connects different networks using IP addresses, an access point brings Wi-Fi clients onto the wired LAN, and a firewall decides which traffic is allowed through.
