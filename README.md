# Network Security Lab – VLAN, DHCP, PAT, ACL, NTP & SSH

A segmented and hardened company network built from scratch in **Cisco Packet Tracer** as part of my IT Security studies. The goal was to design a small business network that is segmented by department, encrypted, and easy to monitor.

> All addresses in this repo are lab/example addresses (RFC 5737 / private ranges). No real credentials or production data are included.

## What this lab demonstrates

| Area | Implementation |
|------|----------------|
| **Network segmentation** | Three departments (HR, IT, Sales) in separate VLANs, plus a dedicated management VLAN |
| **Router-on-a-stick** | 802.1Q trunks and subinterfaces so one router serves all VLAN gateways |
| **DHCP** | Automatic addressing per VLAN, with the first addresses excluded for static devices |
| **Access Control Lists** | VLANs isolated from each other; the Sales VLAN blocked from the web server |
| **PAT & NAT** | Internal clients share one public address; inbound HTTPS forwarded to a web server |
| **NTP** | All routers and switches sync to a central time server for accurate log timestamps |
| **Hardening** | SSH-only remote access, console/enable passwords, management SVIs, unused ports shut down |

## Topology (addressing)

| Segment | Network | Gateway |
|---|---|---|
| VLAN 10 – HR | 10.10.10.0/24 | 10.10.10.1 |
| VLAN 20 – IT | 10.10.20.0/24 | 10.10.20.1 |
| VLAN 30 – Sales | 10.10.30.0/24 | 10.10.30.1 |
| VLAN 99 – Management | 10.10.99.0/24 | 10.10.99.1 |
| WAN (R1–R2) | 198.51.100.0/30 | R1 .1 / R2 .2 |
| LAN B (web server) | 172.16.50.0/24 | 172.16.50.1 |

Clients reach the published website at `https://198.51.100.2`.

## Why it is built this way

- **Deny by default.** ACLs start from the assumption that traffic is blocked, and only the needed flows are permitted. The Sales VLAN is explicitly denied toward the WAN and the web server.
- **Management on its own VLAN.** Switch management interfaces live in VLAN 99 so administration is separated from user traffic.
- **Accurate time matters.** NTP keeps every device on the same clock, so logs line up when investigating an incident.
- **Least exposure.** Only SSH is allowed for remote access (Telnet sends everything in clear text), and every unused switch port is shut down.

## Files

- [`network-config.txt`](network-config.txt) – full device configuration (R1, R2, S1, S10, S20, S30), server settings, and a verification/demo checklist.

## What I learned

Security is built in layers. Each control on its own is simple, but together they make a network much harder to abuse. Testing and troubleshooting mattered as much as configuration — for example, a single missing `permit ip any any` at the end of an ACL silently blocked NTP replies and kept the clock from ever syncing.

---
*Built with Cisco Packet Tracer. Part of the IT-säkerhetsspecialist programme.*
