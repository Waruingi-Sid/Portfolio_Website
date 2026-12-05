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

*More projects coming soon: Multi-Layer IT Infrastructure Monitoring Stack & Segmented Enterprise Firewall/VLAN Architecture.*
