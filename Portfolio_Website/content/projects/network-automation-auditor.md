---
title: "Network Automation & Security Compliance Auditor"
date: 2026-12-05
draft: false
tags: ["Python", "Netmiko", "Network Security", "DevSecOps", "GitOps"]
summary: "Automated SSH configuration auditor and drift-detection engine built with Python, Netmiko, and YAML policy-as-code."
---

### Problem Statement
Manual configuration reviews across switches, firewalls, and access points are slow, error-prone, and often miss unauthorized changes (configuration drift) made outside maintenance windows.

### Solution Architecture
I built a CLI-driven **Network Automation & Security Compliance Auditor** in Python that:
1. **Enforces Policy-as-Code:** Evaluates device configurations against a YAML security baseline (checking SSHv2 enforcement, VTY Telnet restrictions, SNMPv3 usage, password encryption, and NTP synchronization).
2. **Secures Credentials:** Connects to live devices over SSH via **Netmiko** using environment-variable credential injection rather than plaintext secrets.
3. **Tracks Configuration Drift:** Compares current configurations against Git-tracked snapshots using unified diffs and automatically commits changes with timestamped audit logs.

### Source Code & Sample Reports
- **GitHub Repository:** [Waruingi-Sid/Network-Automation-Auditor](https://github.com/Waruingi-Sid/Network-Automation-Auditor)
