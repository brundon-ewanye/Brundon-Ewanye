<div align="center">

<img src="assets/portfolio-banner.svg" alt="Brundon Ewanye, Infrastructure, Cybersecurity, DevOps, Cloud" width="100%">

**Infrastructure Engineering · Cybersecurity · DevOps · Cloud · AI for IT Operations**

*Je conçois des infrastructures, je les sécurise, je les supervise et j'automatise leur exploitation.*
<br>
*I design infrastructure, secure it, monitor it and automate how it runs.*

![Disponible](https://img.shields.io/badge/DISPONIBLE-ALTERNANCE_F%C3%89V._2027-1f9d55?style=flat-square&labelColor=0b3d24) ![FR / EN](https://img.shields.io/badge/FR_%2F_EN-bilingue-2f6bff?style=flat-square&labelColor=071230)

### 🌐 [Voir mon portfolio web : brundonewanye.fr](https://brundonewanye.fr)

[LinkedIn](https://www.linkedin.com/in/brundon-ewanye-33623b2b7) · [GitHub](https://github.com/brundon-ewanye) · [Portfolio web](https://brundonewanye.fr)

[About](#about-me) · [What I build](#what-i-build) · [Projects](#engineering-projects) · [Toolkit](#technical-toolkit) · [Activity](#github-activity) · [Principles](#engineering-principles) · [Contact](#contact)

</div>

---

## About me

**🇫🇷** Je suis étudiant en Bachelor 3 « Administration d'infrastructures sécurisées » à l'IPSSI. Mon travail part d'un besoin réel (une PME, un parc de serveurs, un service à protéger) et va jusqu'à la mise en place, le test et la documentation. Mes projets couvrent le réseau et les identités, la supervision, le cloud Azure, Linux et l'automatisation, et un prototype d'IA appliquée aux opérations réseau. Je poursuis en Master of Science Cloud à EPITECH à partir de février 2027 et je recherche une alternance de 12 à 24 mois, au rythme de 2 semaines d'école pour 6 semaines en entreprise.

**🇬🇧** I am a third-year Bachelor student in secure infrastructure administration at IPSSI. I start from a concrete need (an SME, a server estate, a service to protect) and carry the work through to deployment, testing and documentation. My projects cover networking and identity, monitoring, Azure cloud, Linux and automation, and a prototype of AI applied to network operations. I start a Master of Science in Cloud at EPITECH in February 2027 and I am looking for a 12 to 24 month work-study placement (2 weeks at school, 6 weeks at the company).

> Tous les projets ci-dessous sont des **laboratoires ou prototypes pédagogiques**, pas des environnements de production. Chaque fiche indique ce qui est collectif, ce qui est simulé et quelles sont les limites.
> *Every project below is an educational **lab or prototype**, not a production environment. Each case study states what was done as a team, what is simulated, and where the limits are.*

---

## What I build

| 🏗️ **Secure infrastructure** | 📈 **Observability** |
|---|---|
| Réseaux, VLAN, VPN, Active Directory, sauvegardes<br>*Networks, VLAN, VPN, AD, backups* | Prometheus, Grafana, Loki, Zabbix, Azure Monitor<br>*Metrics, logs, alerts* |
| ⚙️ **Automation** | 🤖 **AI & NetOps** |
| **Ansible, Docker, CI/CD**<br>*Idempotent playbooks, containers, pipelines* | **MCP, Python, IA locale**<br>*MCP server (simulated APIs), local LLM* |

---

## Engineering projects

Cinq études de cas techniques, chacune avec architecture, mesures de sécurité, validation et limites.
*Five technical case studies, each with architecture, security measures, validation and limits.*

### <img src="assets/icons/01-multisite.svg" width="28" align="center" alt=""> 01 · Infrastructure multisite sécurisée

**FR** Refonte d'un réseau de PME répartie sur deux sites : VLAN, pfSense, VPN site à site, annuaire Active Directory avec RODC, sauvegardes chiffrées et supervision.
**EN** Redesign of a two-site SME network: VLANs, pfSense, site-to-site VPN, Active Directory with RODC, encrypted backups and monitoring.

`Proxmox VE` `pfSense` `VLAN` `OpenVPN` `Active Directory` `RODC` `LAPS` `PingCastle` `Nmap` `Zabbix` `Proxmox Backup Server`

*Projet d'équipe · POC en laboratoire / Team project · lab proof of concept*

[📁 Dépôt / Repository](https://github.com/brundon-ewanye/infra-multisite-securisee) · [📖 Étude de cas / Case study](case-studies/01-secure-multisite-infrastructure.md)

### <img src="assets/icons/02-observability.svg" width="28" align="center" alt=""> 02 · Supervision d'infrastructure répartie

**FR** Chaîne de supervision complète sur un conteneur Debian : métriques, tableaux de bord, alertes jusqu'à la notification, journaux centralisés et panneau SLA.
**EN** End-to-end monitoring stack on a Debian container: metrics, dashboards, alerts through to notification, centralised logs and an SLA panel.

`Prometheus` `Grafana` `Alertmanager` `Loki` `Promtail` `node_exporter` `windows_exporter` `blackbox_exporter` `snmp_exporter` `Docker Compose`

*Projet de formation, laboratoire / Course project, lab*

[📁 Dépôt / Repository](https://github.com/brundon-ewanye/Supervision-infra-repartie) · [📖 Étude de cas / Case study](case-studies/02-distributed-observability.md)

### <img src="assets/icons/03-netops-mcp.svg" width="28" align="center" alt=""> 03 · NetOps MCP

**FR** Serveur MCP en lecture seule qui permet à un assistant IA d'interroger une infrastructure réseau, avec validation des entrées et journal d'audit. **Les API F5 BIG-IP et EfficientIP sont simulées.**
**EN** Read-only MCP server that lets an AI assistant query network infrastructure, with input validation and audit logging. **The F5 BIG-IP and EfficientIP APIs are simulated.**

`Python` `MCP` `Docker` `pytest` `GitHub Actions`

*Projet personnel · prototype avec API simulées / Personal project · prototype with mocked APIs*

[📁 Dépôt / Repository](https://github.com/brundon-ewanye/netops-mcp) · [📖 Étude de cas / Case study](case-studies/03-netops-mcp.md)

### <img src="assets/icons/04-azure.svg" width="28" align="center" alt=""> 04 · Azure : infrastructure, stockage et supervision

**FR** Réseau virtuel, deux VM Windows, IIS, diagnostic d'une panne réseau, stockage Blob avec jeton SAS, partage de fichiers et alerte Azure Monitor.
**EN** Virtual network, two Windows VMs, IIS, network incident diagnosis, Blob storage with SAS token, file share and an Azure Monitor alert.

`Microsoft Azure` `Azure CLI` `VNet` `NSG` `Windows Server 2025` `IIS` `Blob Storage` `SAS` `Azure Files` `Azure Monitor` `Log Analytics`

*Projet en binôme · laboratoire Azure / Pair project · Azure lab*

[📁 Dépôt / Repository](https://github.com/brundon-ewanye/azure-infra_stockage-supervision) · [📖 Étude de cas / Case study](case-studies/04-azure-infrastructure.md)

### <img src="assets/icons/05-linux-ai.svg" width="28" align="center" alt=""> 05 · Administration Linux, Docker, IA locale et DHCP

**FR** Serveur Rocky Linux 9 en installation minimale, IA locale en conteneurs, service DHCP et automatisation d'un parc Debian avec Ansible.
**EN** Minimal Rocky Linux 9 server, local AI in containers, a DHCP service and Ansible automation of a Debian fleet.

`Rocky Linux 9` `Debian 12` `Docker` `Ollama` `Open WebUI` `DeepSeek R1 1.5B` `Ansible` `isc-dhcp-server`

*Projet de formation, laboratoire / Course project, lab*

[📁 Dépôt / Repository](https://github.com/brundon-ewanye/admin-linux-rocky-docker-ia-dhcp) · [📖 Étude de cas / Case study](case-studies/05-linux-ai-automation.md)

---

## Technical toolkit

Les technologies sont rattachées aux projets où je les ai réellement utilisées.
*Each technology is tied to the project where I actually used it.*

| Domaine / Domain | Technologies | Projets / Projects |
|---|---|---|
| **Systems & Infrastructure** | Proxmox VE, Rocky Linux 9, Debian 12, Windows Server, Active Directory DS / RODC | 01, 04, 05 |
| **Networking & Security** | pfSense, VLAN 802.1Q, OpenVPN, NSG Azure, LAPS, PingCastle, Nmap | 01, 04 |
| **DevOps & Automation** | Docker, Docker Compose, Ansible, GitHub Actions, pytest, Azure CLI | 03, 04, 05 |
| **Monitoring & Observability** | Prometheus, Grafana, Alertmanager, Loki, Zabbix, Azure Monitor | 01, 02, 04 |
| **Cloud & AI** | Microsoft Azure, Ollama, Open WebUI, serveur MCP | 03, 04, 05 |

---

## GitHub activity

Mes dépôts sont récents et mon activité publique reste modeste : je préfère l'afficher telle qu'elle est. Le graphique de contributions réel de GitHub est affiché sur ma page de profil, sous ce README.
*My repositories are recent and public activity is modest; I would rather show it as it is. GitHub's own contribution graph appears on my profile page, below this README.*

| Dépôt / Repository | Dernière activité / Last activity |
|---|---|
| [infra-multisite-securisee](https://github.com/brundon-ewanye/infra-multisite-securisee) | ![dernier commit](https://img.shields.io/github/last-commit/brundon-ewanye/infra-multisite-securisee?style=flat-square&labelColor=071230&color=00e5ff&label=commit) |
| [Supervision-infra-repartie](https://github.com/brundon-ewanye/Supervision-infra-repartie) | ![dernier commit](https://img.shields.io/github/last-commit/brundon-ewanye/Supervision-infra-repartie?style=flat-square&labelColor=071230&color=00e5ff&label=commit) |
| [netops-mcp](https://github.com/brundon-ewanye/netops-mcp) | ![dernier commit](https://img.shields.io/github/last-commit/brundon-ewanye/netops-mcp?style=flat-square&labelColor=071230&color=00e5ff&label=commit) |
| [azure-infra_stockage-supervision](https://github.com/brundon-ewanye/azure-infra_stockage-supervision) | ![dernier commit](https://img.shields.io/github/last-commit/brundon-ewanye/azure-infra_stockage-supervision?style=flat-square&labelColor=071230&color=00e5ff&label=commit) |
| [admin-linux-rocky-docker-ia-dhcp](https://github.com/brundon-ewanye/admin-linux-rocky-docker-ia-dhcp) | ![dernier commit](https://img.shields.io/github/last-commit/brundon-ewanye/admin-linux-rocky-docker-ia-dhcp?style=flat-square&labelColor=071230&color=00e5ff&label=commit) |

---

## Engineering principles

| Principe | Ce que cela veut dire concrètement |
|---|---|
| **Security by design** | Filtrage en « deny by default », moindre privilège, lecture seule, entrées validées, conteneurs non-root. |
| **Automation** | Playbooks Ansible idempotents, déploiements Docker Compose, scripts Azure CLI, CI GitHub Actions. |
| **Observability** | Mesurer avant de conclure : métriques, journaux et alertes testés jusqu'à la notification. |
| **Documentation** | Plan d'adressage, matrice de flux, checklists de recette, une documentation par étape. |
| **Reproducibility** | Piles décrites en fichiers (Compose, playbooks, scripts) pour être rejouées. |
| **Honest engineering** | Je distingue labo, POC et production, travail collectif et personnel, réel et simulé. |

---

## Contact

Je suis ouvert aux échanges avec les équipes Infrastructure, Cybersécurité, DevOps et Cloud, notamment pour une alternance à partir de février 2027.
*Open to conversations with Infrastructure, Cybersecurity, DevOps and Cloud teams, in particular for a work-study placement starting February 2027.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Brundon_Ewanye-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brundon-ewanye-33623b2b7)
[![Portfolio](https://img.shields.io/badge/Portfolio-brundonewanye.fr-00e5ff?style=flat-square&labelColor=071230)](https://brundonewanye.fr)

<sub>Les études de cas et captures sont mises à jour au fil de l'évolution des dépôts. Voir la [feuille de route](PORTFOLIO-ROADMAP.md). / Case studies and screenshots evolve with the repositories. See the [roadmap](PORTFOLIO-ROADMAP.md).</sub>
