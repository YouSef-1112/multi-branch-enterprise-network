# Multi-Branch Enterprise Network (Cairo & Minya)

## Overview
A multi-branch enterprise network simulation connecting **Cairo** and **Minya** branches with a routed core/WAN backbone and dedicated server infrastructure. The network uses serial links and **OSPF (Area 0)** dynamic routing to exchange routes and maintain reachability across branches and servers.

## Topology & Routing Summary
- **Cairo Branch:** Connected via serial links (`192.168.1.100/24` to Minya and `192.168.2.100/24` to Router 3) with local branch routing (`192.168.10.100/24` through `192.168.60.100/24`) advertised into **OSPF Process 1 (Area 0)**.
- **Minya Branch:** Connected via serial links (`192.168.1.101/24` to Cairo and `192.168.3.100/24` to Router 3) with local branch routing (`192.168.110.100/24` through `192.168.160.100/24`) advertised into **OSPF Process 1 (Area 0)**.
- **Core / Distribution & Server Infrastructure:**
  - **Router 3:** Connects serial links (`192.168.2.101/24`, `192.168.3.101/24`, `192.168.4.100/24`) and the `172.15.0.0/16` segment hosting **Company Website** (`172.15.1.1/16`, gateway `172.15.100.100`).
  - **Router 4:** Connects over `192.168.4.101/24` (`Se0/1/0`) and routes `172.16.0.0/16` and `172.17.0.0/16` for **Facebook Server** (`172.16.1.1/16`, gateway `172.16.100.100`) and **Youtube Server** (`172.17.1.1/16`, gateway `172.17.100.100`).

## WAN Links & Server Addressing

| Device / Server | Interface / Segment | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Company Website** | Router 3 (`Fa0/0` -> `172.15.0.0/16`) | `172.15.1.1` | `255.255.0.0` | `172.15.100.100` |
| **Facebook Server** | Router 4 (`Fa0/0` -> `172.16.0.0/16`) | `172.16.1.1` | `255.255.0.0` | `172.16.100.100` |
| **Youtube Server** | Router 4 (`Fa0/1` -> `172.17.0.0/16`) | `172.17.1.1` | `255.255.0.0` | `172.17.100.100` |
| **Cairo <-> Minya** | `Se0/1/0` | `192.168.1.100` <-> `192.168.1.101` | `255.255.255.0` | Routed via OSPF (Area 0) |
| **Cairo <-> Router 3** | `Se0/1/1` (Cairo) / `Se0/1/1` (R3) | `192.168.2.100` <-> `192.168.2.101` | `255.255.255.0` | Routed via OSPF (Area 0) |
| **Minya <-> Router 3** | `Se0/1/1` (Minya) / `Se0/1/0` (R3) | `192.168.3.100` <-> `192.168.3.101` | `255.255.255.0` | Routed via OSPF (Area 0) |
| **Router 3 <-> Router 4** | `Se0/0/0` (R3) / `Se0/1/0` (R4) | `192.168.4.100` <-> `192.168.4.101` | `255.255.255.0` | Routed via OSPF (Area 0) |

## Verification
- Tested end-to-end connectivity from host `HR 2` to `192.168.120.1` with `0%` packet loss (`4/4` received).
- Verified static IP and default gateway assignments across **Company Website**, **Facebook Server**, and **Youtube Server** and OSPF Area 0 route advertisement across all routers.
