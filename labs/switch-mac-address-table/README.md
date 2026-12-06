# Lab: Switch and MAC Address Table (Cisco Packet Tracer)

**Date:** 2026-12-06

## Goal
See how a switch learns MAC addresses and forwards frames across two switches.

## Topology
- 2 switches (2960), 4 PCs, one subnet: `192.168.1.0/24`
- PC0, PC1 on Switch0; PC2, PC3 on Switch1
- Switch0 Fa0/3 <-> Switch1 Fa0/3 (inter-switch link)

| Link | Cable |
|------|-------|
| PC to switch | Copper straight-through |
| Switch to switch | Copper cross-over |

| Device | IP | Mask |
|--------|----|------|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

![Topology](images/topology.png)
![Inter-switch link](images/inter-switch-link.png)

## Steps
1. Run `show mac address-table` on Switch0 (table is almost empty).
2. Ping PC0 to PC3.
3. Run `show mac address-table` on Switch0 again.

## Result
![MAC table after ping](images/mac-table-after-ping.png)

| MAC | Port | Device |
|-----|------|--------|
| 0007.ec79.8c78 | Fa0/1 | PC0 |
| 0007.ece2.9301 | Fa0/3 | PC3 (behind Switch1) |
| 0060.3edb.a603 | Fa0/3 | Switch1 port |

## What I learned
- A switch learns the **source MAC** of each frame and stores it with the port it arrived on.
- It uses the **destination MAC** to decide where to forward the frame.
- Switch0 does not know which port PC3 uses on Switch1; it only knows to send traffic for PC3 out of Fa0/3.
- More than one MAC on a port means another switch (or hub) is behind it.
- A switch does not store its own MAC in its MAC address table.
- When a link goes down, the entries learned on that port are removed.

## Mistake and fix
I first used cross-over cables for PC to switch and straight-through for switch to switch. Links still came up because the 2960 has Auto MDI-X, but the standard choice is straight-through for PC to switch and cross-over for switch to switch.
