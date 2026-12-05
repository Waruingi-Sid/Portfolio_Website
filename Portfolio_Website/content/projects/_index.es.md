---
title: "Proyectos"
---

## 🛡 Auditor Automatizado de Configuración y Cumplimiento de Red
**Tecnologías:** Python • Netmiko • YAML Policy-as-Code • GitOps • Linux  
**Código fuente:** [Waruingi-Sid/Network-Automation-Auditor](https://https://github.com)

### Problema
Las revisiones manuales de configuración en switches, firewalls y puntos de acceso son lentas y propensas a pasar por alto cambios no autorizados.

### Arquitectura de la solución
1. **Política como código:** Evalúa configuraciones frente a una línea base de seguridad en YAML (SSHv2, bloqueo de Telnet en VTY, SNMPv3, cifrado de contraseñas y NTP).
2. **Credenciales seguras:** Conexión SSH mediante **Netmiko** utilizando variables de entorno.
3. **Detección de desviaciones (Drift):** Compara configuraciones actuales con instantáneas en Git y registra los cambios automáticamente.
