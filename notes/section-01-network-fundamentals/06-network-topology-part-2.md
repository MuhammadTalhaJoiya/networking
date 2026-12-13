# 06. Types of Network Topology: Part 2

**Date:** 2026-12-14
**Source:** Section 1, Lecture 6

## Full mesh
- Every device connects directly to every other device.
- Number of links for n devices: **n(n-1)/2** (5 devices need 10 links).
- Pros: very reliable; multiple paths and no single point of failure.
- Cons: expensive and complex to cable and configure.
- Today: used for critical links such as core and WAN backbones.

## Partial mesh
- Some devices are fully connected, others have only one or two links.
- A compromise between cost and redundancy.
- Common in WANs and the internet.

## Point-to-point
- A direct link between exactly two devices, such as a leased line, a serial link, or two routers connected back to back.

## Hub-and-spoke
- A central site (hub) connects to many remote sites (spokes); spokes talk to each other through the hub.
- Pros: cost-effective, centralised control.
- Cons: the hub is a single point of failure and a possible bottleneck.
- Today: common in WANs (head office to branches) and VPN designs.

## Hybrid
- A combination of two or more topologies.
- Real networks are almost always hybrid.

## Comparison
| Topology | Cabling cost | Fault tolerance | Typical use |
|----------|--------------|-----------------|-------------|
| Full mesh | Very high | Excellent | Core, critical links |
| Partial mesh | High | Good | WAN, internet |
| Point-to-point | Low | None (single link) | Router to router, leased line |
| Hub-and-spoke | Low to medium | Poor at the hub | WAN, branch offices |
| Hybrid | Varies | Varies | Real-world networks |

## Related lab
See `labs/network-topologies` for Packet Tracer builds of star, hub, ring and a router mesh.

## One-line summary
More links mean more redundancy but more cost: full mesh is the most reliable and most expensive, while hub-and-spoke and point-to-point are cheap but have fewer backup paths.
