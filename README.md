# Enterprise University Campus Network (DEPI Cisco CCNA)

Multi-building enterprise network design, Low-Level Design (LLD) documentation, and full Cisco Packet Tracer simulation built as the final capstone project for the **Digital Egypt Pioneers Initiative (DEPI) — Cisco Network Administrator** track.

## Repository Contents

| File | Description |
|---|---|
| `project_complet_1.pkt` | Complete Cisco Packet Tracer topology (core, distribution, access, WAN, servers, and wireless APs) |
| `LLD Template.pdf` | 38-page Low-Level Design document covering physical topology, IP/VLAN addressing, port mapping, routing, and hardening |
| `University Networking Project using Packet Tracer[1].pptx` | Project defense presentation deck |

## Architecture Overview

- **Core & Distribution:** Redundant multilayer switching backbone built on 4× Cisco Catalyst 3650 switches (`Ml3sw_Core`, `Ml3SW_Backup`) with dual-router WAN edge (`Core_Router`, `Backup_Router`) and inter-building routing (`Bulid_2_router`).
- **Access Layer:** Cisco Catalyst 2960 switches serving segmented administrative, faculty, and lab wings, plus Lightweight Access Points for wireless coverage.
- **Core Services:** Dedicated DHCP, DNS, Syslog, TFTP, and internal mail servers.

## VLAN & Subnet Plan

| VLAN ID | Department / Segment | Default Gateway | Subnet Mask |
|---:|---|---|---|
| 10 | Admin | `192.168.1.1` / `192.168.2.1` | `255.255.255.0` |
| 20 | HR | `192.168.2.1` | `255.255.255.0` |
| 30 | Finance | `192.168.3.1` | `255.255.255.0` |
| 40 | Business | `192.168.4.1` | `255.255.255.0` |
| 50 | Computers & Engineering | `192.168.5.1` | `255.255.255.0` |
| 60 | Design | `192.168.6.1` | `255.255.255.0` |
| 70 | Student Labs | `192.168.7.1` | `255.255.255.0` |
| 80 | IT | `192.168.8.1` | `255.255.255.0` |
| 90 | Staff | `192.168.9.1` | `255.255.255.0` |
| 100 | Building 2 Student Lab | `192.168.10.1` | `255.255.255.0` |

## Protocols & Security Hardening

- **Switching:** Access and 802.1Q trunk port assignments, Inter-VLAN routing via SVIs.
- **Routing & WAN:** EIGRP dynamic routing across campus routers and ISP WAN link.
- **Management & Hardening:** AAA authentication for device access, NTP time synchronization, login banners, Syslog/TFTP telemetry, and disabling unused services.

## How to Open

1. Install **Cisco Packet Tracer** (version 8.x or newer).
2. Open `project_complet_1.pkt` directly in Packet Tracer to inspect live switch/router configs and run end-to-end ping/simulation traces.
3. Refer to `LLD Template.pdf` for the full port mapping matrix and CLI configuration blocks.

## Credits

Built with the DEPI Cisco Network Administrator capstone team under the supervision of **Eng. Amr Reda**.
