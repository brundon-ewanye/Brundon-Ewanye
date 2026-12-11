# Feuille de route du portfolio / Portfolio roadmap

[← Retour au portfolio](README.md)

Ce document liste ce qui reste à ajouter. Il ne contient aucune activité fictive : chaque ligne est une tâche à faire, pas un résultat.
*This file lists what is still to be added. Every line is a task, not an achievement.*

## À faire en priorité / Next up

- [ ] Compléter les blocs « À compléter par Brundon » des études de cas 01, 04 et 05 (contribution personnelle, difficultés vécues), ou les supprimer.
- [ ] Ajouter des captures réelles dans `assets/screenshots/` (liste ci-dessous), puis les relier dans les études de cas.
- [ ] Rejouer le playbook Ansible du projet 05 et capturer le `changed=0` pour documenter l'idempotence.
- [ ] Vérifier le badge CI du dépôt `netops-mcp` et le mentionner ici s'il est vert.

## Captures prévues / Planned screenshots

| Projet | Capture | Nom de fichier suggéré |
|---|---|---|
| 01 | Tableau de bord Zabbix | `01-zabbix-dashboard.png` |
| 01 | PingCastle avant / après | `01-pingcastle-before-after.png` |
| 01 | Restauration Proxmox Backup Server | `01-pbs-restore.png` |
| 02 | Tableau de bord Grafana SLA | `02-grafana-sla.png` |
| 02 | Alerte déclenchée et notification | `02-alert-notification.png` |
| 03 | MCP Inspector, liste des 5 outils | `03-mcp-inspector.png` |
| 03 | GIF de démonstration `client_demo.py` | `03-demo.gif` |
| 04 | Règle d'alerte Azure Monitor | `04-azure-alert.png` |
| 04 | Page IIS de MACHINE1 | `04-iis-page.png` |
| 05 | Open WebUI avec le modèle local | `05-open-webui.png` |
| 05 | Client DHCP, `ip a` | `05-dhcp-client.png` |

## Idées d'évolution / Ideas

- Faire évoluer NetOps MCP (jeton, TLS, NetBox) et mettre à jour l'étude de cas 03.
- Ajouter une démonstration en ligne si un dépôt le permet, avec le lien dans la fiche concernée.
- Ajouter un sixième projet seulement quand son dépôt existe et a été relu.

## Règles de mise à jour / Update rules

- Une étude de cas change quand son dépôt change, pas avant.
- Aucun chiffre, aucune capture ni aucune technologie qui ne soit pas dans un dépôt ou dans mes notes.
- Distinguer toujours : collectif ou personnel, laboratoire ou production, réel ou simulé.
