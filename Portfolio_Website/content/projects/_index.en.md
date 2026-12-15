---
title: "Projects"
---

## 🛡 Network Automation & Security Compliance Auditor
**Tech Stack:** Python • Netmiko • YAML Policy-as-Code • GitOps • Linux  
**Source Code:** [Waruingi-Sid/Network-Automation-Auditor](https://github.com/Waruingi-Sid/Network-Automation-Auditor)

### Problem Statement
Manual configuration reviews across enterprise switches, firewalls, and access points are slow, inconsistent, and often miss unauthorized changes (configuration drift) made outside maintenance windows.

### Solution Architecture
I engineered a CLI-driven security auditing and drift-tracking engine that:
1. **Enforces Policy-as-Code:** Evaluates device configurations against a YAML security baseline (verifying SSHv2 enforcement, VTY Telnet restrictions, SNMPv3 usage, password encryption, and NTP synchronization).
2. **Secures Credentials:** Connects to live network hardware over SSH via **Netmiko** using environment-variable credential injection rather than plaintext secrets.
3. **Tracks Configuration Drift:** Compares live configurations against Git-tracked snapshots using unified diffs and automatically commits changes with timestamped audit logs.

---

### 📊 Multi-Layer IT Infrastructure Monitoring & Resilience Stack

**Tech Stack:** Proxmox VE • LXC • LibreNMS • Prometheus • SmokePing • ZeroTier • Linux Networking • GitHub Actions (`gitleaks`)  
**Source Code:** [Waruingi-Sid/IT-Monitoring](https://github.com)

#### Problem Statement
Single-point monitoring tools fail to capture both device-level SNMP health and per-ISP WAN jitter/packet loss, while unisolated backup targets risk exhausting hypervisor root storage during routine snapshots.

#### Solution Architecture
I architected and documented a lightweight, fault-tolerant observability stack on Proxmox VE:

1. **Multi-Layer Telemetry:** Deployed unprivileged LXC containers for **LibreNMS** (SNMP polling & centralized `UDP/514` Syslog ingestion across firewalls, controllers, and access points), **Prometheus** (`15s` metric scraping + `pve-exporter`), and **SmokePing** (pinned to individual WAN uplinks via firewall Policy-Based Routing).
2. **Self-Healing Host Networking & Zero-Trust Access:** Engineered metric-based wired-to-wireless failover (`nic1` metric `100` -> `wlp3s0` metric `200`), host NAT isolation, and out-of-band management via Tailscale and a self-hosted ZeroTier controller.
3. **Storage Resilience & Automated Secret Guardrails:** Isolated `vzdump` snapshots onto a dedicated `400 GB` LVM-thin volume with `is_mountpoint yes` guardrails, Architecture Decision Records (ADRs), operational runbooks, and pre-commit + GitHub Actions `gitleaks` sanitization checks.

---

## 🔐 Enterprise VLAN Segmentation & Guest Isolation
**Stack:** Sophos Firewall • Omada SDN • D-Link L2 • 802.1Q Trunks • Bash  
**Repo:** [VLAN-Segmentation-Guest-Isolation](https://github.com/Waruingi-Sid/VLAN-Segmentation-Guest-Isolation)

Designed a zero-outage migration from a flat LAN to six isolated VLANs (`MGMT`, `SERVERS-PRINT`, `CORP-STAFF`, `VOICE-VOIP`, `IOT-CCTV`, and `GUEST-WIFI`). Centralized DHCP and top-down RFC1918 `DROP` ACLs on Sophos Firewall while configuring native `VLAN 10` 802.1Q trunks across Omada and D-Link switches, backed by ADRs, a cutover runbook, and an automated Bash isolation audit script.
