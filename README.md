# Multi-Branch Enterprise Network (Cairo & Minya)

## Overview
Multi-branch enterprise network connecting **Cairo** and **Minya** branches with core/server routers using **802.1Q VLAN sub-interfaces**, **switch access/trunk ports**, **OSPF (Area 0)** dynamic routing, and **static IPv4 addressing**.

## Cairo Branch — Routers, Switches, VLANs & Subnets

| Segment / VLAN | Device & Configured Ports / Interfaces | IPv4 Address | Subnet Mask | Subnet |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Switch 1: `Fa0/1`–`Fa0/3` (Access)<br>Cairo Router: `Fa0/0.10` (dot1Q 10) | `192.168.10.100` (Gateway) | `255.255.255.0` | `192.168.10.0/24` |
| **VLAN 20** | Switch 2 & Switch 3: `Fa0/1` (Access)<br>Cairo Router: `Fa0/1.20` (dot1Q 20) | `192.168.20.100` (Gateway) | `255.255.255.0` | `192.168.20.0/24` |
| **VLAN 30** | Switch 2 & Switch 3: `Fa0/2` (Access)<br>Cairo Router: `Fa0/1.30` (dot1Q 30) | `192.168.30.100` (Gateway) | `255.255.255.0` | `192.168.30.0/24` |
| **VLAN 40** | Switch 2 & Switch 3: `Fa0/3` (Access)<br>Cairo Router: `Fa0/1.40` (dot1Q 40) | `192.168.40.100` (Gateway) | `255.255.255.0` | `192.168.40.0/24` |
| **VLAN 50** | Switch 2 & Switch 3: `Fa0/4`–`Fa0/5` (Access)<br>Cairo Router: `Fa0/1.50` (dot1Q 50) | `192.168.50.100` (Gateway) | `255.255.255.0` | `192.168.50.0/24` |
| **VLAN 60** | Switch 2 & Switch 3: `Fa0/6` (Access)<br>Cairo Router: `Fa0/1.60` (dot1Q 60) | `192.168.60.100` (Gateway) | `255.255.255.0` | `192.168.60.0/24` |
| **Trunk Links** | Switch 1: `Fa0/24` (Trunk)<br>Switch 2 & Switch 3: `Fa0/7`, `Fa0/24` (Trunk) | — | — | — |
| **WAN Link (Cairo ↔ Minya)** | Cairo Router: `Se0/1/0` | `192.168.1.100` | `255.255.255.0` | `192.168.1.0/24` |
| **WAN Link (Cairo ↔ Router 3)** | Cairo Router: `Se0/1/1` | `192.168.2.100` | `255.255.255.0` | `192.168.2.0/24` |

## Minya Branch — Routers, Switches, VLANs & Subnets

| Segment / VLAN | Device & Configured Ports / Interfaces | IPv4 Address | Subnet Mask | Subnet |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `Sw1Minia`: `Fa0/1`–`Fa0/3` (Access)<br>Minya Router: `Fa0/0.10` (dot1Q 10) | `192.168.110.100` (Gateway) | `255.255.255.0` | `192.168.110.0/24` |
| **VLAN 20** | `Sw2Minia` & `Sw3Minia`: `Fa0/1` (Access)<br>Minya Router: `Fa0/1.20` (dot1Q 20) | `192.168.120.100` (Gateway) | `255.255.255.0` | `192.168.120.0/24` |
| **VLAN 30** | `Sw2Minia` & `Sw3Minia`: `Fa0/2` (Access)<br>Minya Router: `Fa0/1.30` (dot1Q 30) | `192.168.130.100` (Gateway) | `255.255.255.0` | `192.168.130.0/24` |
| **VLAN 40** | `Sw2Minia` & `Sw3Minia`: `Fa0/3` (Access)<br>Minya Router: `Fa0/1.40` (dot1Q 40) | `192.168.140.100` (Gateway) | `255.255.255.0` | `192.168.140.0/24` |
| **VLAN 50** | `Sw2Minia` & `Sw3Minia`: `Fa0/4`–`Fa0/5` (Access)<br>Minya Router: `Fa0/1.50` (dot1Q 50) | `192.168.150.100` (Gateway) | `255.255.255.0` | `192.168.150.0/24` |
| **VLAN 60** | `Sw2Minia` & `Sw3Minia`: `Fa0/6` (Access)<br>Minya Router: `Fa0/1.60` (dot1Q 60) | `192.168.160.100` (Gateway) | `255.255.255.0` | `192.168.160.0/24` |
| **Trunk Links** | `Sw1Minia`: `Fa0/24`, `Gig0/1` (Trunk)<br>`Sw2Minia`: `Fa0/24`, `Gig0/1` (Trunk)<br>`Sw3Minia`: `Fa0/24`, `Gig0/2` (Trunk) | — | — | — |
| **WAN Link (Minya ↔ Cairo)** | Minya Router: `Se0/1/0` (`clock rate 64000`) | `192.168.1.101` | `255.255.255.0` | `192.168.1.0/24` |
| **WAN Link (Minya ↔ Router 3)** | Minya Router: `Se0/1/1` | `192.168.3.100` | `255.255.255.0` | `192.168.3.0/24` |

## Core Routers & Servers

| Device / Server | Configured Interface / Role | IPv4 Address | Subnet Mask | Default Gateway / Peer | Subnet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router 3** | `Fa0/0` (Server/LAN) | `172.15.100.100` | `255.255.0.0` | — | `172.15.0.0/16` |
| **Router 3** | `Se0/1/1` (`clock rate 64000`) | `192.168.2.101` | `255.255.255.0` | Peer: Cairo `Se0/1/1` (`192.168.2.100`) | `192.168.2.0/24` |
| **Router 3** | `Se0/1/0` (`clock rate 64000`) | `192.168.3.101` | `255.255.255.0` | Peer: Minya `Se0/1/1` (`192.168.3.100`) | `192.168.3.0/24` |
| **Router 3** | `Se0/0/0` | `192.168.4.100` | `255.255.255.0` | Peer: Router 4 `Se0/1/0` (`192.168.4.101`) | `192.168.4.0/24` |
| **Router 4** | `Se0/1/0` (`clock rate 64000`) | `192.168.4.101` | `255.255.255.0` | Peer: Router 3 `Se0/0/0` (`192.168.4.100`) | `192.168.4.0/24` |
| **Router 4** | `Fa0/0` | `172.16.100.100` | `255.255.0.0` | — | `172.16.0.0/16` |
| **Router 4** | `Fa0/1` | `172.17.1.100` | `255.255.0.0` | — | `172.17.0.0/16` |
| **Company Website** | Server on Router 3 (`Fa0/0`) | `172.15.1.1` | `255.255.0.0` | `172.15.100.100` | `172.15.0.0/16` |
| **Facebook Server** | Server on Router 4 (`Fa0/0`) | `172.16.1.1` | `255.255.0.0` | `172.16.100.100` | `172.16.0.0/16` |
| **Youtube Server** | Server on Router 4 (`Fa0/1`) | `172.17.1.1` | `255.255.0.0` | `172.17.100.100` | `172.17.0.0/16` |

## Routing & Verification
- **OSPF Process 1 (Area 0)** advertises the configured branch subnets, serial WAN links, and `172.15.0.0/16`, `172.16.0.0/16`, and `172.17.0.0/16` server networks.
- Verified connectivity from host `HR 2` to `192.168.120.1` (`0%` packet loss, `4/4` replies).
```[cite: 2, 3, 4, 5, 6]
