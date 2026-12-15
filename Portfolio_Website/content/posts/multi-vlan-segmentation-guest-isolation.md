+++
title = "Zero-Outage Multi-VLAN Segmentation and Guest-to-Printer Isolation on Sophos and Omada"
date = "2026-12-15"
description = "Migrating a multi-office flat LAN to six isolated VLANs with 802.1Q trunking across Sophos Firewall, TP-Link Omada, and D-Link switches—blocking Guest Wi-Fi from internal printers and servers."
tags = ["networking", "vlan", "sophos", "omada", "firewall", "security"]
+++

## The Risk of Flat Multi-Office Networks

In many small-to-medium enterprises and hospitality deployments, every device—Windows Servers, PBX gateways, CCTV NVRs, shared HP/Epson network printers, staff laptops, and visitor smartphones—shares a single untagged broadcast domain (`VLAN 1`). Any guest connecting to Wi-Fi can immediately discover network printers via mDNS/SNMP, probe internal management interfaces, or attempt lateral movement across endpoints.

To eliminate this exposure without disrupting daily operations across four offices, I designed and documented a zero-outage migration to a **6-VLAN segmented architecture** using an upstream **Sophos Firewall**, **TP-Link Omada SDN** (core switch + 4 EAP access points), and an **Office 1 D-Link Layer 2 switch**.

## 6-VLAN Architecture & Centralized DHCP

Rather than splitting DHCP and routing across multiple switches, all Layer 3 sub-interfaces (`Port1.10`–`Port1.99`) and DHCP pools are centralized on the **Sophos Firewall** (Router-on-a-Stick model) so every inter-VLAN packet passes through stateful firewall inspection:

| VLAN ID | Name | Subnet | Security Zone | Assigned Infrastructure |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `MGMT` | `10.10.10.0/24` | `MGMT_ZONE` | Sophos mgmt, Omada Controller, Omada & D-Link switches, 4x EAPs |
| **20** | `SERVERS-PRINT` | `10.10.20.0/24` | `SERVER_ZONE` | Windows Domain/File Servers, Monitoring LXCs, HP & Epson printers |
| **30** | `CORP-STAFF` | `10.10.30.0/24` | `LAN_ZONE` | Staff PCs, MacBooks, company mobile devices & PDAs (`Corp-WiFi`) |
| **40** | `VOICE-VOIP` | `10.10.40.0/24` | `VOICE_ZONE` | Desk IP phones, PBX & VoIP gateways |
| **50** | `IOT-CCTV` | `10.10.50.0/24` | `IOT_ZONE` | NVRs, IP cameras & building sensors |
| **99** | `GUEST-WIFI` | `10.10.99.0/24` | `GUEST_ZONE` | Visitor Wi-Fi (`Guest-WiFi` SSID — internet-only) |

## Multi-Vendor 802.1Q Trunking & Native VLAN Pinning

A common pitfall when introducing VLANs to Omada and D-Link hardware is losing controller adoption mid-cutover. To prevent management lockouts:
1. **Native VLAN 10 (`MGMT`):** Every trunk link—from Sophos `Port1` to the Omada Core Switch, down to the Office 1 D-Link switch, and out to all four Omada EAPs—uses **VLAN 10** as the untagged Native VLAN (`PVID = 10`).
2. **Deprecate Default `VLAN 1`:** Once management interfaces migrate to `10.10.10.0/24`, `VLAN 1` membership is stripped from all active switch ports to remove VLAN-hopping vectors.
3. **Edge Port Isolation (Office 1 D-Link):** Network printers are pinned to untagged `VLAN 20` (`Ports 3–4`) with static DHCP reservations (`10.10.20.20–25`), while staff workstations are isolated on `VLAN 30` (`Ports 5–12`).

## Defense-in-Depth Guest-to-Printer Isolation

Blocking visitor devices from reaching internal printers and servers relies on two independent enforcement layers:
1. **Layer 2 Radio Client Isolation (Omada EAP):** The `Guest-WiFi` SSID (`VLAN 99`) enables **Guest Network** isolation at the access point radio level, preventing wireless peers from scanning or ARP-spoofing one another.
2. **Layer 3 Top-Down Firewall Precedence (Sophos):** Because firewalls evaluate rules top-to-bottom, an explicit `DROP` rule (`GUEST_ZONE -> ANY_RFC1918_INTERNAL`) is placed at **Rule #1** above `ALLOW_GUEST_INTERNET` (**Rule #2**). Staff on `VLAN 30` print across subnets via a dedicated rule permitting only `TCP 9100, 631, 515` to the `HP_Epson_Printers` host group.

## Automated Isolation Verification

To validate isolation after cutover, a lightweight Bash audit script (`verify-isolation.sh`) runs from a client connected to `Guest-WiFi`—confirming `10.10.99.x` DHCP assignment, verifying outbound internet reachability (`1.1.1.1`), and asserting that ICMP probes and raw print port (`TCP 9100`) connections to `10.10.20.20` are dropped.

**Full configs, firewall ACL matrices, ADRs, and cutover runbooks:** [Waruingi-Sid/VLAN-Segmentation-Guest-Isolation](https://github.com)
