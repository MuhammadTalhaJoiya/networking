# 05. Types of Network Topology: Part 1

**Date:** 2026-12-12
**Source:** Section 1, Lecture 5

## What is a topology
The layout of a network: how devices (nodes) are arranged and connected.
- **Physical topology:** the actual cabling and placement of devices.
- **Logical topology:** how data actually flows between devices, whatever the cabling looks like.

A hub-based star is physically a star but logically a bus, because the hub repeats every frame to all ports.

## Bus
- All devices share one backbone cable, with terminators at both ends.
- Pros: cheap, little cable.
- Cons: one cable break takes the whole network down; many collisions; hard to troubleshoot; slow with many devices.
- Today: obsolete (old coaxial Ethernet).

## Ring
- Each device connects to exactly two neighbours, forming a loop. Data travels in one direction, often controlled by a token (Token Ring).
- FDDI uses a **dual ring**, with a second ring as backup.
- Pros: orderly access, no collisions.
- Cons: with a single ring one failure can break the network; adding a device disrupts it.
- With switches, a physical ring needs **STP**, which blocks one port to prevent loops.

## Star
- Every device connects to a central switch (or hub).
- Pros: easy to manage and troubleshoot; one cable failure affects only one device; easy to add devices.
- Cons: the central device is a single point of failure; needs more cable.
- Today: the most common LAN topology.

## Extended star (tree / hierarchical)
- Several stars linked together, for example access switches connected to distribution switches, then to core switches.
- Pros: scalable and organised.
- Cons: if a higher-level device fails, everything below it loses connectivity.
- Today: the standard enterprise campus design (core, distribution, access).

## Comparison
| Topology | Cabling cost | Fault tolerance | Typical use |
|----------|--------------|-----------------|-------------|
| Bus | Low | Poor | Legacy |
| Ring | Medium | Poor (single ring) | Service provider rings |
| Star | Medium | Medium (switch is a single point of failure) | LANs |
| Extended star | Medium to high | Medium to high | Enterprise campus |

## One-line summary
Bus and ring are mostly historical, while star and extended star (built on switches) are what real LANs use today.
