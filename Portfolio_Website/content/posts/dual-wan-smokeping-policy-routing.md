+++
title = "Measuring Dual-WAN ISP Health Accurately with SmokePing and Policy-Based Routing"
date = "2026-12-08"
description = "Why standard load-balanced ICMP probes hide ISP degradation—and how firewall Policy-Based Routing pins SmokePing telemetry to individual WAN uplinks."
tags = ["networking", "smokeping", "observability", "dual-wan", "firewall"]
+++

## The Problem with Load-Balanced Monitoring

In enterprise and hospitality environments running Dual-WAN ISP uplinks (active-active load balancing or automatic failover), standard ICMP latency monitors often produce misleading metrics. When a monitoring probe sends pings to `1.1.1.1` or `8.8.8.8` through a load-balanced gateway, the firewall dynamically hashes sessions across **WAN1** and **WAN2**—masking packet loss or high jitter on a degraded secondary link until failover occurs.

## Architecture: Deterministic Probe Pinning

To isolate each ISP uplink's true latency, jitter, and packet loss profile, I paired an unprivileged **SmokePing** LXC container (`CT 103`) on Proxmox VE with explicit **Policy-Based Routing (PBR)** rules on the Edge Firewall:

| Probe Target | Destination | Firewall PBR Rule | Telemetry Purpose |
| :--- | :--- | :--- | :--- |
| `WAN1_Primary` | `1.1.1.1` | Pinned exclusively to **WAN1** | Measures Primary ISP latency, jitter, and loss |
| `WAN2_Secondary` | `8.8.8.8` | Pinned exclusively to **WAN2** | Measures Secondary ISP latency, jitter, and loss |
| `Default_Path` | `9.9.9.9` | Production failover/weighted route | Reflects active user internet experience |
| `DNS_Lookup` | Edge Resolver | Local `dig` query probe | Isolates local DNS latency from upstream ISP transit |

## Host-Level Uplink Resilience

To ensure the monitoring node itself survives local switch or cable faults, the Proxmox host uses metric-based dual-uplink routing:
- **Primary Wired (`nic1`):** `metric 100`
- **Backup Wireless (`wlp3s0`):** `metric 200` (managed via `wpa_supplicant`)

If `nic1` drops, outbound NAT traffic from the LXC monitoring bridge (`vmbr0`) and inbound service port forwards seamlessly fail over to `wlp3s0` without interrupting telemetry collection.

## Result

Operations teams gain clear, per-ISP "smoke" graphs showing exact jitter spikes and micro-outages per carrier—making ISP SLA escalation objective and evidence-driven.
