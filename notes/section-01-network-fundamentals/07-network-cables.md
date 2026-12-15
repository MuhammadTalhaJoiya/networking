# 07. Types of Network Cables

**Date:** 2026-12-15
**Source:** Section 1, Lecture 7

## Media types
| Media | Signal | Notes |
|-------|--------|-------|
| Twisted pair (UTP / STP) | Electrical | Most common in LANs; RJ-45 connector; max 100 m per segment |
| Coaxial | Electrical | Older Ethernet, cable TV and broadband |
| Fiber optic | Light | Long distance, high speed, immune to electromagnetic interference |

## Twisted pair
- **UTP** (unshielded) is the standard LAN cable. **STP** (shielded) adds shielding for noisy environments.
- Wires are twisted in pairs to reduce interference.
- Categories (typical speeds over a 100 m run):
  - Cat5e: up to 1 Gbps
  - Cat6: up to 1 Gbps (10 Gbps only over short runs, about 55 m)
  - Cat6a: up to 10 Gbps
- Connector: **RJ-45**. Wiring standards: **T568A** and **T568B**.

## Fiber optic
- **Single-mode:** thin core, one light path, very long distances (kilometres).
- **Multi-mode:** wider core, shorter distances (building or campus).
- Pros: high bandwidth, long reach, no EMI, harder to tap. Cons: costlier, more delicate.

## Ethernet cable types (copper)
| Cable | Wiring | Connects |
|-------|--------|----------|
| Straight-through | Same standard on both ends (B to B) | Different device types: PC to switch, switch to router, switch to AP |
| Crossover | T568A on one end, T568B on the other | Same device types: PC to PC, switch to switch, router to router, PC to router |
| Console (rollover) | Pins reversed end to end | PC to the Console port of a switch or router, for configuration |

- Modern devices often have **Auto-MDIX**, which detects the cable type, so the wrong cable may still work. The standard choice is still straight-through for different devices and crossover for like devices.
- A console cable carries no network data. It is used to configure the device (for example with PuTTY over serial).

## Quick memory aid
- Different devices: straight-through.
- Same devices: crossover.
- Configuring a device: console.

## One-line summary
Twisted pair (UTP with RJ-45) is the everyday LAN cable, fiber is for long distance and speed, and choosing straight-through, crossover or console depends on what you are connecting.
