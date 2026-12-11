# 02 · Supervision d'infrastructure répartie

[← Retour au portfolio](../README.md) · [📁 Dépôt GitHub](https://github.com/brundon-ewanye/Supervision-infra-repartie)

| | |
|---|---|
| **Type** | Projet de formation, laboratoire |
| **Cadre** | Bachelor « Administration d'infrastructures sécurisées », formation Supervision, volets 1 à 3 |
| **Statut** | Laboratoire sur un conteneur LXC Debian (Proxmox) |
| **Auteur indiqué** | Brundon Ewanye (la section « Contributeurs » du dépôt est vide) |

> **EN summary.** Course lab that builds a complete monitoring chain on a Debian LXC container: Prometheus and exporters for metrics, Grafana dashboards, Alertmanager rules tested through to the notification, Loki and Promtail for centralised logs, and an SLA panel. It is a lab, not a production deployment.

## 1. Présentation du projet

Une chaîne de supervision complète, déployée avec Docker Compose sur un conteneur Debian, qui surveille plusieurs machines et services d'une salle machine. Elle est construite en trois volets progressifs : outillage Docker, métriques et PromQL, puis infrastructure répartie.

## 2. Problématique et objectifs

La supervision doit répondre à quatre questions :

1. Les machines sont-elles disponibles ?
2. Les services répondent-ils, vus de l'extérieur ?
3. Qui est prévenu en cas de panne ?
4. Les journaux permettent-ils d'analyser la cause ?

## 3. Architecture technique

Prometheus n'interroge pas directement les équipements réseau : il passe par des *exporters* qui traduisent les protocoles natifs (SNMP, ICMP) en métriques HTTP. Le déploiement se fait en Docker Compose sur un CT Proxmox sous Debian. Un conteneur doit joindre l'hôte par son adresse IP, pas par `localhost`.

| Composant | Rôle | Port |
|---|---|---|
| Prometheus | collecte, stockage, règles | 9090 |
| Grafana | tableaux de bord, Explore | 3000 |
| node_exporter | métriques Linux | 9100 |
| windows_exporter | métriques Windows Server | 9182 |
| blackbox_exporter | sondes HTTP et ICMP | 9115 |
| snmp_exporter | SNMP vers Prometheus | 9116 |
| Alertmanager | routage des alertes | 9093 |
| Loki (avec Promtail) | journaux centralisés | 3100 |
| Portainer / Dozzle / Uptime Kuma | outillage Docker (volet 1) | 9443 / 8888 / 3001 |
| Boîte SMTP de test | réception des notifications | 8025 |

## 4. Schéma d'architecture

*Flux de supervision / Monitoring data flow*

```mermaid
flowchart LR
  subgraph CT["CT Debian, Docker Compose"]
    PROM["Prometheus :9090"]
    GRAF["Grafana :3000"]
    AM["Alertmanager :9093"]
    LOKI["Loki :3100"]
    PT["Promtail"]
    BB["blackbox_exporter :9115"]
    SNMP["snmp_exporter :9116"]
  end
  NODE["node_exporter :9100<br/>machines Linux"]
  WIN["windows_exporter :9182<br/>Windows Server"]
  NET["Équipement réseau SNMP"]
  SVC["Services à sonder HTTP / ICMP"]
  MAIL["Boîte SMTP de test :8025"]

  PROM -->|scrape| NODE
  PROM -->|scrape| WIN
  PROM -->|scrape| BB
  PROM -->|scrape| SNMP
  BB -.->|sonde| SVC
  SNMP -.->|SNMP| NET
  PROM -->|alertes| AM
  AM -->|notification SMTP| MAIL
  PT -->|journaux| LOKI
  GRAF -->|PromQL| PROM
  GRAF -->|LogQL| LOKI
```

## 5. Technologies utilisées

Prometheus, Grafana, node_exporter, windows_exporter, blackbox_exporter, snmp_exporter, Alertmanager, Loki, Promtail, Docker Compose, Portainer, Dozzle, Uptime Kuma, sur Proxmox VE et Debian.

## 6. Réalisations concrètes

- **Volet 1 (Docker)** : pilotage de Docker avec Portainer, premier niveau de supervision avec Uptime Kuma, lecture des journaux de conteneurs avec Dozzle, premier `docker-compose.yml`, volumes nommés et publication de ports.
- **Volet 2 (charge et PromQL)** : déploiement de Prometheus, Grafana et node_exporter, relevé de quatre mesures en PromQL, charge CPU contrôlée de 5 minutes, comparaison de fenêtres `rate` de 1 et 5 minutes.
- **Volet 3 (infrastructure répartie)** : second agent, sondes blackbox, équipement réel de la salle, quatre règles d'alerte déclenchées jusqu'à la notification, journaux dans Loki, comptage des échecs d'authentification, panneau SLA.

## 7. Mesures de sécurité

- Un accès au socket Docker (`/var/run/docker.sock`) équivaut à un accès root. Portainer le reçoit en lecture-écriture, Dozzle en lecture seule.
- Le paramètre `for` des règles d'alerte limite les fausses alertes.
- Détection de force brute : une requête Loki repère une répétition d'échecs d'authentification depuis une même source sur un intervalle court.

## 8. Tests et validation

Le dépôt n'a pas de section « tests ». La validation repose sur :

- la charge CPU de 5 minutes du volet 2, qui permet d'observer l'effet de la fenêtre `rate` ;
- le déclenchement réel des quatre règles d'alerte du volet 3, jusqu'à l'arrivée de la notification dans une boîte SMTP de test.

## 9. Résultats documentés

Le dépôt documente un comportement, pas des chiffres de performance : les alertes se déclenchent et la notification arrive, les journaux sont interrogeables dans Loki, et un panneau SLA est construit. Aucune métrique chiffrée n'est annoncée.

Enseignements consignés :

- `up` indique seulement que le dernier scrape a réussi, pas que la machine est saine ;
- une fenêtre `rate` longue lisse le signal et retarde la détection ;
- sans Alertmanager déclaré dans `prometheus.yml`, une règle se déclenche mais personne n'est prévenu.

## 10. Difficultés rencontrées et limites

- Le dépôt n'a pas de section « Limites ». Les points ci-dessus sont ceux qu'il consigne comme points de vigilance.
- La pile tourne sur un seul conteneur de laboratoire : aucune redondance n'est décrite dans le dépôt.
- La validation des notifications se fait avec une boîte SMTP de test, pas avec un canal d'astreinte réel.

## 11. Captures et lien vers le dépôt

Emplacements prévus pour mes propres captures (dans `assets/screenshots/`) :

- Tableau de bord Grafana (SLA).
- Règle d'alerte déclenchée et notification reçue.
- Requête Loki sur les échecs d'authentification.

Le dépôt contient déjà un schéma et des captures dans `docs/img/`.

📁 **Dépôt** : <https://github.com/brundon-ewanye/Supervision-infra-repartie>
