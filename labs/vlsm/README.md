# Lab: VLSM (Cisco Packet Tracer)

**Date:** 2026-12-18

## Goal
Practise **VLSM (Variable Length Subnet Mask)**: split one network into subnets of different sizes so each subnet gets only the addresses it needs.

## Topology
3 routers (2911) connected in a triangle, and one PC on each router.

![Topology](images/topology.png)

## Address plan
The LANs come from one network, **192.168.1.0/24**, split with different masks. The router-to-router links use **/30** subnets from 10.0.0.0.

| Subnet | Mask | Usable hosts | Gateway (router) | PC |
|--------|------|--------------|------------------|----|
| 192.168.1.0/26 | 255.255.255.192 | 62 | Router0 g0/0 = 192.168.1.1 | PC1 = 192.168.1.2 |
| 192.168.1.64/27 | 255.255.255.224 | 30 | Router1 g0/0 = 192.168.1.65 | PC0 = 192.168.1.88 |
| 192.168.1.96/28 | 255.255.255.240 | 14 | Router2 g0/0 = 192.168.1.97 | PC2 = 192.168.1.109 |

| Router link | Subnet | Addresses |
|-------------|--------|-----------|
| Router0 g0/1 and Router1 g0/1 | 10.0.0.0/30 | 10.0.0.1 and 10.0.0.2 |
| Router0 g0/2 and Router2 g0/1 | 10.0.0.4/30 | 10.0.0.5 and 10.0.0.6 |
| Router1 g0/2 and Router2 g0/2 | 10.0.0.8/30 | 10.0.0.9 and 10.0.0.10 |

(The link pairs are read from the interface IPs shown below.)

## Interface details
| | |
|---|---|
| Router0 | ![Router0](images/router0-interfaces.png) |
| Router1 | ![Router1](images/router1-interfaces.png) |
| Router2 | ![Router2](images/router2-interfaces.png) |

PC settings (IP, mask, gateway):

![PC0](images/pc0-ip-config.png)
![PC1](images/pc1-ip-config.png)
![PC2](images/pc2-ip-config.png)

## Test
Ping from PC0 (192.168.1.88) to PC2 (192.168.1.109), which is in another subnet behind another router.

![Ping PC0 to PC2](images/ping-pc0-to-pc2.png)

- The first attempt had 1 timeout (3 of 4 replies): the first packet is lost while ARP resolves the MAC address.
- The second attempt got **4 of 4 replies, 0% loss**.
- `TTL=126` shows the packet crossed **2 routers** (128 minus 2).

## Notes
- Method: list the host requirements, allocate the largest subnet first, then the smaller ones, and use `/30` for router-to-router links.
- Each LAN is its own subnet, so each PC needs the router interface IP of its own LAN as the default gateway.

## Files
- `vlsm-lab.pkt`: the Packet Tracer lab file. Open it in Cisco Packet Tracer to see the topology, subnets and configuration.
