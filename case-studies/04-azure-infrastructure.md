# 04 · Azure : infrastructure, stockage et supervision

[← Retour au portfolio](../README.md) · [📁 Dépôt GitHub](https://github.com/brundon-ewanye/azure-infra_stockage-supervision)

| | |
|---|---|
| **Type** | Projet en binôme (Brundon Ewanye et Lionel Feunou), laboratoire |
| **Cadre** | Bachelor « Administration d'infrastructures sécurisées », IPSSI |
| **Statut** | Laboratoire Azure, région France Central |
| **Source de cette fiche** | README du dépôt (les documents `docs/01` à `docs/06` n'ont pas été relus en détail) |

> **EN summary.** Pair lab on Microsoft Azure: a virtual network sized for 40 workstations, two Windows VMs, an IIS web service, a network incident that was diagnosed and recovered, Blob storage with a read-only SAS token, an Azure Files share, and an Azure Monitor CPU alert with e-mail notification. Azure CLI scripts accompany parts 1, 4 and 6.

## 1. Présentation du projet

Mise en place d'une infrastructure complète sur Microsoft Azure : réseau virtuel, machines virtuelles Windows, service web, diagnostic d'une panne, stockage cloud et supervision.

## 2. Problématique et objectifs

- Dimensionner un réseau à partir d'un besoin métier : **40 postes**.
- Déployer et administrer des machines virtuelles Windows dans un réseau virtuel protégé par un NSG.
- Exposer un service web de façon contrôlée.
- Stocker des documents avec un accès au moindre privilège.
- Être alerté d'une surcharge, et prouver que l'alerte fonctionne.

## 3. Architecture technique

| Ressource | Nom | Détail |
|---|---|---|
| Groupe de ressources | `LAN1` | France Central |
| Réseau virtuel | `Machine1` | 10.0.0.0/16 |
| Sous-réseau | `default` | 10.0.0.0/26, dimensionné pour 40 postes |
| VM serveur | `MACHINE1` | Windows Server 2025 Datacenter, Standard B2s |
| VM cliente | `MACHINE2` | Windows 10, même sous-réseau |
| Compte de stockage | `stgtpb3…` | StorageV2, Standard, LRS, France Central |
| Espace Log Analytics | `law-tp-supervision` | rattaché à Azure Monitor |

## 4. Schéma d'architecture

```mermaid
flowchart TB
  NET(("Internet"))
  subgraph RG["Groupe de ressources LAN1, France Central"]
    subgraph VNET["VNet Machine1, 10.0.0.0/16"]
      subgraph SUB["Sous-réseau default, 10.0.0.0/26, protégé par NSG"]
        VM1["MACHINE1<br/>Windows Server 2025<br/>IIS"]
        VM2["MACHINE2<br/>Windows 10"]
      end
    end
    STG[("Compte de stockage<br/>Blob documents, SAS<br/>File Share partage-b3")]
    LAW["Log Analytics<br/>law-tp-supervision"]
    MON["Azure Monitor<br/>alerte CPU moyenne 60 % sur 5 min"]
    AG["Groupe d'actions<br/>e-mail"]
  end
  NET -->|"port 80, règle NSG"| VM1
  SUB -->|"Blob, SAS / File Share, SMB port 445"| STG
  SUB -.->|"métriques de la VM"| MON
  MON --- LAW
  MON --> AG
```

Le schéma du dépôt (`docs/img/schema-azure.svg`) fait foi. Celui-ci résume les relations décrites dans le README.

## 5. Technologies utilisées

Microsoft Azure, Azure CLI, VNet, NSG, Windows Server 2025 Datacenter, Windows 10, IIS, Blob Storage, jeton SAS, Azure Files, Azure Monitor, Log Analytics.

## 6. Réalisations concrètes

1. **Réseau et VM** : groupe de ressources, VNet, sous-réseau, deux VM, règles NSG. Le choix du /26 (62 adresses selon le calcul classique) vient de la contrainte de 40 postes, alors qu'un /27 n'en offre que 30.
2. **Service web IIS** : installation d'IIS, page d'accueil personnalisée, accès public ouvert par une règle NSG sur le port 80.
3. **Incident réseau** : carte réseau passée en IP statique sans passerelle, ce qui coupe la session RDP. Récupération par remplacement de l'interface réseau depuis le portail.
4. **Stockage Blob et SAS** : conteneur `documents`, refus de l'accès anonyme vérifié, puis jeton SAS en lecture seule à courte expiration.
5. **Azure File Share** : partage `partage-b3` monté comme lecteur réseau, après diagnostic du blocage du port 445.
6. **Supervision** : Azure Monitor activé, charge CPU générée, alerte à 60 % d'utilisation moyenne sur 5 minutes, notification par e-mail via un groupe d'actions.

Des scripts Azure CLI accompagnent les parties 1, 4 et 6 (dossier `scripts/`).

## 7. Mesures de sécurité

- **NSG** : refus par défaut, ouverture ciblée du port 80 pour le service web.
- **Stockage** : accès anonyme au conteneur refusé et vérifié.
- **Jeton SAS** : lecture seule et expiration courte, pour appliquer le moindre privilège sans diffuser les clés du compte de stockage.
- **Réseau** : la règle `AllowVnetInBound` suffit à la communication entre les VM du même VNet.

## 8. Tests et validation

- Accès anonyme au Blob refusé, accès par SAS validé.
- Montage du File Share testé, avec diagnostic de l'échec.
- Alerte validée en **déclenchant réellement** la charge CPU, jusqu'à la réception de la notification.
- Récupération de la VM après l'incident réseau.

## 9. Résultats documentés

Le README ne présente pas de résultats chiffrés. Les enseignements consignés :

- dimensionner un sous-réseau à partir du besoin réel ;
- le NSG refuse par défaut, ce qui est un comportement attendu et non une panne ;
- la résolution de noms est assurée par le résolveur interne d'Azure (168.63.129.16) ;
- une passerelle absente coupe l'accès distant à une VM à IP statique ;
- une alerte doit être déclenchée réellement pour valider toute la chaîne.

## 10. Difficultés rencontrées et limites

Trois cas sont documentés dans le dépôt :

- **Perte de session RDP** causée par une IP statique sans passerelle (partie 3).
- **Échec de montage du File Share** à cause du blocage du port 445 (partie 5).
- **Ping en échec** pris pour une panne alors que le NSG bloquait ICMP et HTTP par défaut.

Limites :

- Environnement de laboratoire, mono-région, sans haute disponibilité décrite.
- Remarque personnelle : Azure réserve 5 adresses par sous-réseau, donc le /26 offre 59 adresses réellement utilisables. Cela reste supérieur aux 40 postes visés.
- Le dépôt ne précise pas la répartition du travail dans le binôme.

> ✍️ **À compléter par Brundon** : les parties que j'ai réalisées moi-même dans le binôme avec Lionel Feunou.

## 11. Captures et lien vers le dépôt

Emplacements prévus (dans `assets/screenshots/`) :

- Schéma Azure du dépôt.
- Page IIS servie par MACHINE1.
- Règle d'alerte Azure Monitor et e-mail reçu.

📁 **Dépôt** : <https://github.com/brundon-ewanye/azure-infra_stockage-supervision>
