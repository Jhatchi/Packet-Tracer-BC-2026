# BeCode Corp - Secure Enterprise Network

A secure three-tier enterprise network designed and simulated in Cisco Packet Tracer: VLAN segmentation, HSRP and EIGRP redundancy, an ASA 5505 firewall with an isolated DMZ, least-privilege inter-VLAN ACLs, and a full Layer 2 hardening suite. Built as a team project during the BeCode Brussels Blue & Red Team bootcamp.

[![Tool](https://img.shields.io/badge/tool-Cisco%20Packet%20Tracer-005073.svg)](packet-tracer/becodecorp.pkt)
[![Domain](https://img.shields.io/badge/domain-Network%20Security-1f6feb.svg)](#security-features)
[![Architecture](https://img.shields.io/badge/design-3--tier%20enterprise-lightgrey.svg)](#architecture)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Johan--Emmanuel%20Hatchi-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/johan-emmanuel-hatchi/)

## Topology

![Network topology](docs/topology.png)

Three-tier hierarchy (Access / Distribution / Core) with a dedicated server distribution layer, a firewalled DMZ, and dual-ISP WAN redundancy. Full addressing plan, per-device configuration, and the complete design rationale are in [docs/network-documentation.pdf](docs/network-documentation.pdf).

## Scope

Everything runs inside **Cisco Packet Tracer**. All IP ranges, hostnames and credentials are **lab-only** and describe no real infrastructure. The project is a defensive network design exercise, not a live deployment.

## What it is

An enterprise network for a fictional company, BeCode Corp, designed end to end:

- **Segmentation** into department VLANs (Management, Study, Production, Support National/International, IT) plus dedicated server, DMZ, native and blackhole VLANs.
- **Redundancy** at every layer: HSRP v2 gateway failover (under 10 seconds), EIGRP dynamic routing, dual Layer 3 switches, dual core routers, dual ISP.
- **A firewalled DMZ** hosting a public web server, isolated from the internal network by a Cisco ASA 5505.
- **Least-privilege access control** between VLANs and toward the DMZ, enforced with extended ACLs.
- **A hardened access layer** protecting against common Layer 2 attacks.

## Architecture

| Layer | Devices | Role |
|-------|---------|------|
| WAN Edge | ISP1, ISP2 | Redundant dual-ISP internet access, NAT/PAT |
| Firewall / DMZ | ASA 5505, External Web Server | Inside / Outside / DMZ isolation, 3 security zones |
| Core | CORE1, CORE2 | Inter-layer routing with EIGRP, full redundancy |
| Distribution (user) | SW1/SW2 L3TEAM | User VLAN aggregation, HSRP Active/Standby |
| Distribution (server) | SW1/SW2 L3SERVER | DHCP, DNS, AAA, FTP services, HSRP |
| Access | SW1-6 L2 | Workstation connectivity, one switch per VLAN, DHCP |

## Security features

The design applies defense in depth from the perimeter down to the access ports:

**Perimeter (ASA 5505)**
- Three security zones (Inside 100 / DMZ 50 / Outside 0)
- Static NAT for the DMZ web server, PAT for internal internet access
- `OUTSIDE-IN` ACL allowing only HTTP/HTTPS to the DMZ
- Stateful inspection (HTTP, ICMP)
- `no forward interface Vlan101` to block a DMZ-to-Inside pivot

**Routing and segmentation**
- Extended inter-VLAN ACLs enforcing least privilege (department isolation, DMZ reachable only from IT)
- Centralized DHCP relay (`ip helper-address`)
- Centralized AAA authentication (TACACS+)

**Layer 2 hardening**
- Port Security against MAC flooding
- DHCP Snooping against rogue DHCP servers
- Dynamic ARP Inspection against ARP spoofing / MITM
- BPDU Guard against STP root hijacking
- Native VLAN moved off VLAN 1, unused ports moved to a blackhole VLAN and shut down
- CDP disabled on user-facing ports

**Device hardening**
- SSH only, Telnet disabled
- Type 9 (Scrypt) password hashing, `enable secret`, service password-encryption
- Legal login banner

## Contents

```text
packet-tracer/
  becodecorp.pkt            Cisco Packet Tracer simulation
  network-topology.drawio   Editable topology diagram
docs/
  network-documentation.pdf Full design documentation (addressing, configs, security)
  topology.png              Topology overview
  budget.pdf                Hardware budget for the design
```

## Team and contributions

Built as a BeCode Brussels team assignment by:

- **Johan-Emmanuel Hatchi**
- **Denis**
- **Charles**

This repository is published and maintained by Johan-Emmanuel Hatchi as part of his portfolio. The work is the shared output of the team.

## License

MIT. See [LICENSE](LICENSE).

## About

Built during the **Blue & Red Team cybersecurity bootcamp at BeCode Brussels (2026)**.

Author: **Johan-Emmanuel Hatchi** - [LinkedIn](https://www.linkedin.com/in/johan-emmanuel-hatchi/) - [GitHub](https://github.com/Jhatchi)
