# Lab: Telnet Remote Access to a Router (Cisco Packet Tracer)

**Date:** 2026-12-24

## Goal
Secure a router with passwords and allow remote login over **Telnet**, with a limit on how many users can connect at the same time.

## Topology
- 1 router (2901, `Router2`), 1 switch (2960, `Switch1`), 4 PCs (PC4 to PC7).
- Router `g0/0` connects to the switch; all PCs connect to the switch (one LAN).

## IP plan
| Device | IP | Mask | Gateway |
|--------|----|------|---------|
| Router g0/0 | 192.168.1.1 | 255.255.255.0 | - |
| PCs | 192.168.1.x | 255.255.255.0 | 192.168.1.1 |

Private range 192.168.0.0/16 is used. The PC-side router interface and the PCs are in the **same network**.

## Router configuration
```
enable
configure terminal
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
enable secret <password>
line vty 0 1
 password cnl123
 login
exit
end
write
```

## Limiting users
- Each Telnet session uses one VTY line. The router has 5 lines (0 to 4).
- Only lines that have a password and `login` accept Telnet; the others reject the connection.
- `line vty 0` alone = **1 user** at a time. `line vty 0 1` = **2 users**, and so on.
- A command on a line range **overwrites** the old settings of those lines.
- Lines can be closed completely with `line vty 2 4` then `transport input none`.

## Test
1. From a PC: Desktop > Command Prompt > `ping 192.168.1.1`
2. `telnet 192.168.1.1`, enter the VTY password.
3. Type `enable` and enter the enable secret.
4. Open another session from a second PC to check the user limit.

## Mistakes met while doing the lab
- Typing `198.168.x.x` instead of `192.168.x.x` (198 is a public range).
- Writing `line vty 0` instead of `line vty 0 4`: only line 0 got the password.
- Using `show` in config mode (needs `do show running-config`) and `enable secret` in privileged mode (config mode only).
- `enable` asks for the password only when going from user mode (`>`) to privileged mode (`#`).

## Files
- `telnet-lab.pkt`: the Packet Tracer lab file. Open it in Cisco Packet Tracer to see the topology and configuration.
- Screenshots are still to be added.
