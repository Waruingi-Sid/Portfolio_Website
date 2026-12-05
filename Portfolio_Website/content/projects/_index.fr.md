---
title: "Projets"
---

## 🛡 Auditeur Automatisé de Configuration et Conformité Réseau
**Technologies :** Python • Netmiko • YAML Policy-as-Code • GitOps • Linux  
**Code source :** [Waruingi-Sid/Network-Automation-Auditor](https://https://github.com)

### Problématique
Les revues manuelles de configuration sur les commutateurs, pare-feu et points d'accès sont lentes et exposent l'entreprise aux dérives de configuration non autorisées.

### Architecture de la solution
1. **Politique en tant que code (Policy-as-Code) :** Évalue les configurations par rapport à une référence de sécurité YAML (SSHv2, restriction Telnet VTY, SNMPv3, chiffrement des mots de passe, NTP).
2. **Gestion sécurisée des identifiants :** Connexion SSH via **Netmiko** avec injection de variables d'environnement.
3. **Détection de dérive (Drift Tracking) :** Compare les configurations actives aux instantanés Git et valide automatiquement les modifications avec horodatage.
