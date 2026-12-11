# 01 · Infrastructure multisite sécurisée

[← Retour au portfolio](../README.md) · [📁 Dépôt GitHub](https://github.com/brundon-ewanye/infra-multisite-securisee)

| | |
|---|---|
| **Type** | Projet d'équipe, preuve de concept (POC) sur laboratoire virtualisé |
| **Cadre** | Bachelor 3 « Administration d'infrastructures sécurisées », IPSSI, 2026 |
| **Statut** | Laboratoire. Adresses, noms de domaine et identifiants fictifs, aucun usage en production |
| **Source de cette fiche** | README du dépôt (les fichiers `docs/` n'ont pas été relus ligne à ligne) |

> **EN summary.** Team lab project that redesigns the network of a 50-person SME spread over two sites. It combines VLAN segmentation behind pfSense, an OpenVPN site-to-site tunnel, a hardened Active Directory with a read-only domain controller (RODC) on the remote site, encrypted backups to an isolated Proxmox Backup Server, and Zabbix monitoring. It is a lab proof of concept, not a production system.

## 1. Présentation du projet

Le projet répond à la situation d'une PME de 50 personnes répartie sur deux sites. Il s'agit de remplacer une infrastructure fragile par une architecture segmentée, sécurisée, sauvegardée et supervisée, puis de prouver qu'elle fonctionne par une recette.

## 2. Problématique et objectifs

Faiblesses de l'existant, telles que listées dans le dépôt :

- réseau plat, sans segmentation ;
- filtrage limité à la box opérateur ;
- un seul contrôleur Active Directory ;
- VPN inter-site instable ;
- sauvegardes partielles, jamais testées ;
- aucune supervision.

Objectifs : segmenter et filtrer, relier les deux sites de façon fiable, durcir l'annuaire, sauvegarder avec restauration prouvée, superviser, et valider le tout par une recette.

## 3. Architecture technique

- **Par site** : un pfSense en frontal, un switch manageable en trunk 802.1Q, des hyperviseurs Proxmox VE. La box opérateur est en mode bridge.
- **Liaison inter-site** : tunnel OpenVPN site à site entre les deux pfSense.
- **Routage** : le routage inter-VLAN est centralisé sur pfSense, avec une politique « deny by default ».
- **Identités** : Active Directory DS, avec un RODC sur le site distant.
- **Exploitation** : Zabbix pour la supervision, GLPI authentifié sur l'annuaire (catégories ITIL, trois niveaux de SLA).
- **Sauvegarde** : Proxmox Backup Server isolé.

| VLAN | Usage |
|---|---|
| 10 | Postes |
| 20 | Serveurs |
| 30 | Administration |
| 40 | DMZ |
| 50 | Sauvegarde |
| 60 | Supervision |
| 999 | Natif / parking |

## 4. Schémas d'architecture

*Architecture logique à deux sites / Two-site logical architecture*

```mermaid
flowchart LR
  subgraph S1["Site principal"]
    FW1["pfSense"]
    SW1["Switch trunk 802.1Q"]
    PX1["Proxmox VE"]
    DC["AD DS contrôleur de domaine"]
    FW1 --- SW1 --- PX1
    PX1 --- DC
  end
  subgraph S2["Site distant"]
    FW2["pfSense"]
    SW2["Switch trunk 802.1Q"]
    PX2["Proxmox VE"]
    RODC["RODC lecture seule"]
    FW2 --- SW2 --- PX2
    PX2 --- RODC
  end
  FW1 <-->|"OpenVPN site à site"| FW2
```

*Segmentation par VLAN autour de pfSense / VLAN segmentation around pfSense*

```mermaid
flowchart TB
  FW["pfSense<br/>routage inter-VLAN, deny by default"]
  FW --- V10["VLAN 10 Postes"]
  FW --- V20["VLAN 20 Serveurs"]
  FW --- V30["VLAN 30 Administration"]
  FW --- V40["VLAN 40 DMZ"]
  FW --- V50["VLAN 50 Sauvegarde<br/>Proxmox Backup Server"]
  FW --- V60["VLAN 60 Supervision<br/>Zabbix"]
```

Le placement exact de chaque service par VLAN est détaillé dans `docs/plan-adressage.md` et `docs/matrice-flux.md` du dépôt. Le schéma ci-dessus ne montre que les rôles confirmés par le README.

## 5. Technologies utilisées

Proxmox VE, pfSense, VLAN 802.1Q, OpenVPN, Active Directory DS et RODC, LAPS, PingCastle, Nmap, Zabbix, GLPI, Proxmox Backup Server. Le README justifie chaque choix face à des alternatives.

## 6. Réalisations concrètes

- Plan d'adressage par site et par VLAN, et matrice de flux inter-VLAN et inter-sites.
- Tunnel OpenVPN entre les deux sites.
- Annuaire avec RODC sur le site distant.
- Script PowerShell `scripts/ad-users.ps1` : création de comptes AD, dossiers personnels et ACL.
- Tableaux de bord Zabbix par service et alerting sur seuils.
- GLPI relié à l'annuaire.

## 7. Mesures de sécurité

- **Filtrage** : « deny by default » entre VLAN, routage centralisé sur pfSense.
- **Active Directory** : audit PingCastle, corbeille AD activée, comptes sensibles non délégables, comptes administrateur natifs abandonnés.
- **LAPS** : rotation des mots de passe administrateur locaux.
- **Veille** : suivi d'une CVE touchant pfSense, suivi d'une mise à jour.
- **Sauvegardes** : chiffrées, vers un serveur isolé, avec rétention 7 jours / 4 semaines / 6 mois et copie externalisée.

## 8. Tests et validation

- Scans **Nmap** depuis chaque VLAN pour vérifier la segmentation.
- Mesure du durcissement **avant et après** avec PingCastle.
- Recette par checklist (`docs/recette.md`) : segmentation, filtrage, VPN, santé de l'AD (`dcdiag`, `repadmin`), réplication RODC, LAPS, sauvegardes, restauration complète.

## 9. Résultats documentés

Résultats de restauration relevés dans le README, mesurés sur une VM du laboratoire :

| Indicateur | Objectif | Mesuré |
|---|---|---|
| RTO | moins de 4 h | 12 minutes |
| RPO | moins de 24 h | 1 h 20 |

Ce sont des mesures uniques en laboratoire. Elles montrent que la chaîne sauvegarde et restauration fonctionne, pas qu'elle tiendrait sous la charge d'une production.

## 10. Difficultés rencontrées et limites

- Le dépôt n'a pas de section « Limites ». Il précise que l'environnement est un laboratoire et que les données sont fictives.
- Le dépôt ne détaille pas la répartition des tâches dans l'équipe.
- Les mesures de RTO et RPO portent sur une seule VM de test.

> ✍️ **À compléter par Brundon** : ma contribution précise dans ce projet d'équipe (composants que j'ai mis en place), et un ou deux obstacles techniques que j'ai rencontrés. Ne rien ajouter qui ne soit pas vérifiable dans le dépôt ou dans mes notes.

## 11. Captures et lien vers le dépôt

Emplacements prévus pour mes propres captures (à ajouter dans `assets/screenshots/`, voir le guide de maintenance) :

- Schéma d'architecture du dépôt (`docs/images/`).
- Tableau de bord Zabbix.
- Résultat PingCastle avant / après.
- Journal d'une restauration Proxmox Backup Server.

📁 **Dépôt** : <https://github.com/brundon-ewanye/infra-multisite-securisee>
