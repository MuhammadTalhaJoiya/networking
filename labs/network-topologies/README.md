# Lab: Network Topologies (Cisco Packet Tracer)

**Date:** 2026-12-10

## Files
- `topology-lab.pkt`: the Packet Tracer file with these topologies.

## Goal
Build the basic network topologies in Packet Tracer and check that devices can reach each other with ping.

## 1. Star (switch)
- 1 switch (2960-24TT) with 4 PCs (PC0 to PC3), all links straight-through.
- Every PC connects to the central switch.

![Star topology](images/01-star-topology.png)

## 2. Hub (physical star, logical bus)
- 1 hub with 4 PCs (PC4 to PC7).
- PC5 pings 192.1.1.1 and gets replies.
- A hub repeats every frame out of all other ports, so all PCs share one collision domain.

![Hub topology](images/02-hub-bus-topology.png)

## 3. Ring (switches)
- 3 switches (Switch1, Switch2, Switch3) connected in a triangle with cross-over cables, one PC on each (PC8, PC9, PC10).
- PC9 pings 199.199.199.1 and gets replies.
- One inter-switch link shows an orange light: STP blocks that port to stop a loop.

![Ring topology](images/03-ring-topology.png)

## 4. Mesh (routers)
- 3 routers (2911) connected to each other: Router3, Router4, Router5, one PC on each (PC15, PC16, PC18).
- Each PC is on a different network, and the routers connect them.
- PC15 pings 192.168.5.10 and 192.168.4.2; PC16 pings 192.168.3.2. All get replies, TTL 126 (two routers on the path).
- The first one or two pings can time out while ARP resolves.

![Mesh topology, ping from PC15](images/04-mesh-topology-routers-1.png)
![Mesh topology, ping from PC16](images/04-mesh-topology-routers-2.png)

## What I learned
- Same network: a switch is enough. Different networks: a router is needed.
- Pinging your own IP only tests the local IP setup, not the network.
- A hub is physically a star but logically a bus.
- A switch ring needs STP, which blocks one port. A router mesh has no blocked links; routing decides the path.
- A full mesh of n devices needs n(n-1)/2 links.
