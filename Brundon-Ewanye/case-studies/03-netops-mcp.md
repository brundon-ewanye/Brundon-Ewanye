# 03 · NetOps MCP

[← Retour au portfolio](../README.md) · [📁 Dépôt GitHub](https://github.com/brundon-ewanye/netops-mcp)

| | |
|---|---|
| **Type** | Projet personnel, prototype |
| **Statut** | Prototype de démonstration. **Les API F5 BIG-IP et EfficientIP SOLIDserver sont simulées** par deux fausses API locales |
| **Stack** | Python 3.12, MCP (SDK `mcp` 2.x), Docker, pytest, GitHub Actions |
| **Source de cette fiche** | Code et README du dépôt, lus directement |

> **EN summary.** Personal prototype: a read-only MCP (Model Context Protocol) server that lets an AI assistant query network infrastructure through five tools. The load balancer and IPAM backends are **mocked APIs inspired by F5 iControl REST and EfficientIP SOLIDserver**; the project is not connected to any real F5 or EfficientIP device. The focus is secure design for AI-driven operations: read-only access, input validation, secrets in environment variables, audit logging and a non-root container.

## 1. Présentation du projet

NetOps MCP est un serveur MCP qui expose cinq outils de consultation à un assistant IA : l'état d'un load balancer et d'un outil de gestion DNS/IP. L'idée est de montrer comment donner à une IA un accès utile à une infrastructure réseau sans lui donner la possibilité de la modifier.

> ⚠️ **Honnêteté technique** : aucune connexion à un vrai équipement F5 ou EfficientIP. Les deux backends sont des API simulées, avec des données fictives, écrites pour tester sans matériel.

## 2. Problématique et objectifs

- Permettre à un assistant IA de répondre à des questions d'exploitation réseau (« quels pools sont dégradés ? », « quelles IP sont libres dans ce sous-réseau ? »).
- Réduire le risque propre à l'IA : un modèle peut produire des paramètres inattendus, il faut donc contrôler ce qui entre et limiter ce qui est possible.

## 3. Architecture technique

Le client MCP (inspecteur, script ou assistant IA) parle au serveur en **stdio**. Le serveur interroge en HTTP deux API simulées, sur les ports 8001 (BIG-IP) et 8002 (EfficientIP). Les journaux d'audit partent sur stderr, car stdout est réservé au protocole MCP.

| Outil | Rôle |
|---|---|
| `list_virtual_servers` | VIP du BIG-IP simulé et pool associé |
| `get_pool_status` | état des membres d'un pool, santé `ok`, `degraded` ou `down` |
| `list_degraded_pools` | pools avec au moins un membre `down` |
| `search_dns_record` | recherche DNS dans l'EfficientIP simulé |
| `find_free_ip` | adresses libres d'un sous-réseau (IPAM simulé) |

## 4. Schéma d'architecture

```mermaid
flowchart LR
  C["Client MCP<br/>Inspector, script ou assistant IA"]
  S["netops-mcp<br/>5 outils en lecture seule"]
  B["Fausse API BIG-IP<br/>:8001 simulée"]
  E["Fausse API EfficientIP<br/>:8002 simulée"]
  A[("Journal d'audit<br/>stderr")]
  C -->|"stdio, protocole MCP"| S
  S -->|"HTTP, GET uniquement"| B
  S -->|"HTTP, GET uniquement"| E
  S -.-> A
```

*Le flux d'un appel d'outil / Anatomy of a tool call*

```mermaid
sequenceDiagram
  participant IA as Assistant IA
  participant MCP as netops-mcp
  participant API as API simulée
  IA->>MCP: get_pool_status("pool_api")
  MCP->>MCP: validation par expression régulière
  MCP->>MCP: journal d'audit sur stderr
  MCP->>API: GET /mgmt/tm/ltm/pool/pool_api/members
  API-->>MCP: membres et états
  MCP-->>IA: santé, nombre de membres up, détail
```

## 5. Technologies utilisées

Python 3.12, SDK MCP (`mcp>=2,<3`), `requests`, Starlette et uvicorn pour les API simulées, Docker et Docker Compose, pytest, ruff, GitHub Actions.

## 6. Réalisations concrètes

- Serveur MCP avec cinq outils, dans `server/mcp_server.py`.
- Clients HTTP en lecture seule, dans `server/clients.py`, avec délai maximal de 5 secondes.
- Deux API simulées inspirées de l'iControl REST de F5 et de l'API SOLIDserver, dans `mocks/`, avec authentification Basic.
- Script de démonstration en ligne de commande (`client_demo.py`) et usage possible avec l'interface web MCP Inspector.
- `Dockerfile` et `docker-compose.yml` pour les deux API simulées.
- Intégration continue : lint ruff puis tests pytest sur Python 3.12.

## 7. Mesures de sécurité

| Mesure | Mise en œuvre dans le code |
|---|---|
| Lecture seule | Aucun outil n'écrit : seuls des appels HTTP `GET` partent vers les backends |
| Validation des entrées | Expressions régulières sur les noms (`^[A-Za-z0-9_.-]{1,64}$`), le type DNS et le format du sous-réseau, avant toute requête |
| Borne sur les paramètres | Le nombre d'adresses demandées est limité entre 1 et 10 |
| Secrets | URL, utilisateur et mot de passe lus dans des variables d'environnement (`BIGIP_*`, `EIP_*`) |
| Audit | Chaque appel d'outil est journalisé sur stderr |
| Conteneur | Exécution avec un utilisateur non-root dans le `Dockerfile` |

## 8. Tests et validation

Le fichier `tests/test_tools.py` contient des tests sur :

- la liste des serveurs virtuels ;
- la santé des pools (`ok`, `degraded`, `down`) ;
- la détection des pools dégradés ;
- la recherche DNS (avec et sans résultat) ;
- les IP libres, qui évitent les adresses déjà utilisées ;
- le **rejet d'entrées malveillantes** : `../etc/passwd`, `pool;rm -rf`, un nom de 100 caractères, une chaîne vide, et un sous-réseau suivi de `; DROP`.

La CI GitHub Actions lance ruff puis pytest à chaque push et pull request. Je n'ai pas rejoué les tests pour rédiger cette fiche : l'état de la CI est visible sur le badge du dépôt.

## 9. Résultats documentés

Le dépôt démontre un fonctionnement de bout en bout sur données simulées : un assistant ou un script peut appeler les cinq outils et obtenir des réponses structurées. Aucune métrique de performance n'est annoncée et aucun test n'a été fait sur des équipements réels.

## 10. Difficultés rencontrées et limites

- **Backends simulés** : le comportement face à de vraies API (erreurs, pagination, latence, certificats) n'est pas éprouvé.
- **Authentification** : les API simulées utilisent un identifiant de démonstration, et les clients ont une valeur par défaut de démonstration si les variables d'environnement manquent. À proscrire en production.
- **Validation du sous-réseau** : l'expression régulière contrôle le format, pas la plage numérique des octets.
- **Transport** : stdio seulement, sans authentification d'utilisateur ni limitation de débit.
- Le « compte de service à droits minimaux » est une consigne de déploiement décrite dans le README, pas un mécanisme du code.

Pistes d'évolution notées dans le dépôt : authentification par jeton, TLS vérifié, NetBox comme source de vérité, transport HTTP authentifié, limitation de débit, tests de contrat contre les vraies API.

## 11. Captures et lien vers le dépôt

Emplacements prévus (dans `assets/screenshots/`) :

- Session MCP Inspector listant les cinq outils.
- Sortie de `client_demo.py`.
- Exécution de la CI GitHub Actions.

Un GIF de démonstration pourra être ajouté dans `assets/screenshots/` quand il existera.

📁 **Dépôt** : <https://github.com/brundon-ewanye/netops-mcp>
