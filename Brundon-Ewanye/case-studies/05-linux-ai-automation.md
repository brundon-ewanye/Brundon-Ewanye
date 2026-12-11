# 05 · Administration Linux, Docker, IA locale et DHCP

[← Retour au portfolio](../README.md) · [📁 Dépôt GitHub](https://github.com/brundon-ewanye/admin-linux-rocky-docker-ia-dhcp)

| | |
|---|---|
| **Type** | Projet de formation, laboratoire |
| **Cadre** | Bachelor « Administration d'infrastructures sécurisées » (IPSSI / LeGuideInfo) |
| **Auteur indiqué** | Brundon Ewanye |
| **Statut** | Laboratoire sur Proxmox VE 9 |
| **Source de cette fiche** | README du dépôt (la liste complète des fichiers n'a pas été vérifiée) |

> **EN summary.** Course lab in four parts: a minimal Rocky Linux 9 server, a local AI stack (Ollama and Open WebUI in Docker Compose, with the DeepSeek R1 1.5B model), a DHCP service on 10.10.10.0/24, and an Ansible setup that drives two Debian nodes over SSH with an idempotent role. It is a lab; the README does not document model performance or a recorded Ansible replay.

## 1. Présentation du projet

Un TP en quatre parties qui couvre l'installation et la sécurisation d'un serveur Linux, le déploiement d'une IA locale en conteneurs, un service réseau (DHCP) et l'automatisation d'un petit parc avec Ansible.

## 2. Problématique et objectifs

- Comprendre l'impact du choix de distribution (famille RPM ou famille DEB) sur l'administration.
- Réduire la surface d'attaque dès l'installation.
- Héberger une IA **en local** et la comparer à un modèle cloud, en pensant aux données sensibles (santé, juridique, RGPD).
- Rendre un déploiement reproductible et rejouable sans effet de bord.

## 3. Architecture technique

| Machine | Rôle |
|---|---|
| `lab-rocky-ai01` | Serveur d'IA locale et hôte Docker (Rocky Linux 9) |
| `lot4-dhcp-Brundon` | Serveur DHCP (CT Proxmox 116, Debian 12) |
| `lab-client` | Client de test DHCP (CT Proxmox 117, Debian 12) |
| `lab-ubuntu-srv01` | Control Node Ansible (Ubuntu Server) |
| `lab-debian-lx01` et `lab-debian-lx02` | Managed Nodes Ansible (CT Proxmox, Debian 12) |

Réseau DHCP : `10.10.10.0/24`, plage distribuée de `10.10.10.100` à `10.10.10.200`. Ansible travaille sans agent, par SSH (port 22), avec authentification par clé.

## 4. Schéma d'architecture

```mermaid
flowchart LR
  subgraph PVE["Proxmox VE 9, laboratoire"]
    subgraph AI["lab-rocky-ai01, Rocky Linux 9"]
      OW["Open WebUI"]
      OL["Ollama<br/>deepseek-r1 1.5b"]
      OW -->|"nom de service Docker"| OL
    end
    DHCP["lot4-dhcp-Brundon<br/>isc-dhcp-server<br/>10.10.10.0/24"]
    CLI["lab-client<br/>client de test"]
    CLI -.->|"bail DHCP, plage .100 à .200"| DHCP
    CTRL["lab-ubuntu-srv01<br/>Control Node Ansible"]
    N1["lab-debian-lx01"]
    N2["lab-debian-lx02"]
    CTRL -->|"SSH, sans agent"| N1
    CTRL -->|"SSH, sans agent"| N2
  end
```

## 5. Technologies utilisées

Rocky Linux 9, Debian 12, Ubuntu Server, Docker Engine et Docker Compose, Ollama, Open WebUI, DeepSeek R1 1.5B, isc-dhcp-server, Ansible, NetworkManager, firewalld, Proxmox VE 9.

## 6. Réalisations concrètes

1. **Rocky Linux 9** : installation minimale, IP statique via NetworkManager, mise à jour complète, ouverture de SSH dans firewalld, réglage de l'heure et du fuseau.
2. **Docker et IA locale** : installation de Docker, stack Ollama et Open WebUI décrite en Docker Compose, téléchargement du modèle `deepseek-r1:1.5b`, comparaison avec un modèle cloud via l'API OpenAI.
3. **Serveur DHCP (lot n° 4)** : isc-dhcp-server distribuant `10.10.10.0/24`.
4. **Ansible** : Control Node Ubuntu pilotant deux nodes Debian, commandes ad hoc, playbook, puis rôle idempotent reprenant le lot DHCP.

## 7. Mesures de sécurité

- Installation **minimale** pour réduire la surface d'attaque.
- Pare-feu firewalld avec ouverture ciblée de SSH.
- Ansible par clés SSH, sans agent installé sur les cibles.
- IA hébergée en local : les données restent sur le serveur, ce qui compte pour les données de santé, juridiques ou soumises au RGPD.

## 8. Tests et validation

- **DHCP** : un client obtient réellement un bail dans la plage annoncée, vérifié avec `ip a`.
- **IA locale** : la stack est décrite en Compose et le modèle est téléchargé localement.
- **Ansible** : le playbook est présenté comme idempotent (`changed=0` lors d'un rejeu sur une machine conforme). Le README ne documente pas de rejeu concret.

Enseignement consigné : un service actif ne prouve pas qu'il rend le service attendu, il faut tester côté client.

## 9. Résultats documentés

- Un client DHCP reçoit une adresse dans la plage prévue.
- Le modèle `deepseek-r1:1.5b` est disponible en local et la stack d'IA est reproductible depuis un fichier Compose.
- Open WebUI joint Ollama par le nom de service Docker, plus stable qu'une adresse IP.
- Ansible est agentless : seuls SSH et Python sont nécessaires sur la cible.

Aucune métrique de performance n'est annoncée.

## 10. Difficultés rencontrées et limites

- Le README ne mentionne ni difficultés rencontrées ni limites du lab.
- Il n'indique pas les performances ni la qualité du modèle, ni les durées d'exécution. Un modèle de 1,5 milliard de paramètres sert à démontrer le principe, pas à remplacer un modèle cloud.
- L'idempotence n'est pas prouvée par un rejeu documenté.
- Le local consomme CPU et RAM, ce que le README rappelle.

> ✍️ **À compléter par Brundon** : une difficulté réellement rencontrée (installation, réseau, Ansible) et ce qu'elle t'a appris, uniquement si elle est vérifiable dans tes notes.

## 11. Captures et lien vers le dépôt

Emplacements prévus (dans `assets/screenshots/`) :

- Open WebUI répondant avec le modèle local.
- Résultat `ip a` du client DHCP.
- Sortie d'un rejeu Ansible avec `changed=0` (à produire, pour documenter l'idempotence).

📁 **Dépôt** : <https://github.com/brundon-ewanye/admin-linux-rocky-docker-ia-dhcp>
