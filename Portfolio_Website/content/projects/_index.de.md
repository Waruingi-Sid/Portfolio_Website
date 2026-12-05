---
title: "Projekte"
---

## 🛡 Automatisierter Netzwerk-Konfigurations- & Compliance-Auditor
**Tech-Stack:** Python • Netmiko • YAML Policy-as-Code • GitOps • Linux  
**Quellcode:** [Waruingi-Sid/Network-Automation-Auditor](https://https://github.com)

### Problemstellung
Manuelle Konfigurationsprüfungen auf Switches, Firewalls und Access Points sind zeitaufwendig und übersehen oft unautorisierte Änderungen (Configuration Drift).

### Lösungsarchitektur
1. **Policy-as-Code:** Prüft Gerätekonfigurationen gegen eine YAML-Sicherheitsrichtlinie (SSHv2, Telnet-Sperre auf VTY, SNMPv3, Passwortverschlüsselung, NTP).
2. **Sichere Authentifizierung:** SSH-Verbindung über **Netmiko** mittels Umgebungsvariablen statt Klartext-Passwörtern.
3. **Drift-Erkennung:** Vergleicht aktive Konfigurationen mit Git-Snapshots per Unified Diff und protokolliert Änderungen automatisch.
