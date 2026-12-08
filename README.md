# Simulation d'algorithmes de consensus BFT : PBFT et Tendermint

> Projet académique, Master Big Data et Systèmes Intelligents (BDSI)
> Faculté des Sciences Dhar El Mahraz (FSDM), Université Sidi Mohamed Ben Abdellah (USMBA), Fès
> Année universitaire : 2025/2026

**Auteure :** Ennadir Naima


## 1. Contexte

Dans un système distribué, certains nœuds peuvent être défaillants ou malveillants (fautes byzantines). Un protocole BFT permet aux nœuds honnêtes de s'accorder sur une même valeur tant que le nombre de nœuds byzantins `f` respecte :

```
n ≥ 3f + 1
```

où `n` est le nombre total de nœuds.

## 2. Objectifs

- Simuler le déroulement d'un consensus **PBFT** et **Tendermint** avec un nœud byzantin.
- Illustrer les phases de chaque protocole et leurs seuils de validation.
- Enregistrer les blocs dans **MongoDB** et les consulter avec **Mongo Express**.

## 3. Protocoles simulés

| Protocole | Phases | Seuil de validation (n = 4, f = 1) | Fichier |
|---|---|---|---|
| PBFT | PRE-PREPARE, PREPARE, COMMIT | PREPARE ≥ 2f = 2 ; COMMIT ≥ 2f+1 = 3 | `run_pbft.py` |
| Tendermint | PROPOSE, PREVOTE, PRECOMMIT | PREVOTE et PRECOMMIT ≥ ⌊2n/3⌋+1 = 3 | `run_tendermint.py` |

**Modèle de simulation :**
- 4 nœuds, dont le nœud 0 est byzantin (il vote OUI ou NON au hasard, les autres votent toujours OUI).
- Un seul bloc par exécution, contenant 2 ou 3 transactions fictives (TRANSFER, STAKE, VOTE, DELEGATE).
- Primaire PBFT : `view % n`. Proposeur Tendermint : `(height + round) % n`.

## 4. Architecture du projet

```
bft-simulation/
├── run_pbft.py          # simulation PBFT
├── run_tendermint.py    # simulation Tendermint
├── database.py          # classe DatabaseManager (connexion MongoDB)
├── check_data.py        # vérification des données stockées
├── docker-compose.yml   # MongoDB + Mongo Express
├── requirements.txt     # dépendances Python
└── README.md
```

**Base de données** `bft_simulation` :
- `blocks` : un document par bloc (`algorithm`, `height`, `proposer`, `transactions`, `timestamp`, `committed`).
- `messages` : prévue pour les messages échangés.

## 5. Installation et exécution

**Prérequis :** Python 3.x, Docker et Docker Compose.

```bash
# 1. Cloner le dépôt
git clone https://github.com/L3inba/bft-simulation.git
cd bft-simulation

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer MongoDB et Mongo Express
docker-compose up -d

# 4. Lancer les simulations
python run_pbft.py
python run_tendermint.py

# 5. Vérifier les données enregistrées
python check_data.py
```

| Service | Adresse |
|---|---|
| MongoDB | `localhost:27018` (le port 27017 est évité car souvent occupé) |
| Mongo Express | http://localhost:8080 |

## 6. Paramètres

Les paramètres se modifient au début de chaque script.

| Paramètre | PBFT | Tendermint |
|---|---|---|
| Nombre de nœuds `n` | 4 | 4 |
| Fautes tolérées `f` | 1 | 1 (implicite) |
| Nœud byzantin | nœud 0 | nœud 0 |
| Vue / round | `view = 0` | `round_num = 0` |
| Séquence / hauteur | `sequence = 1` | `height = 1` |

## 7. Résultats attendus

| Scénario | PBFT | Tendermint |
|---|---|---|
| n = 4, f = 1 (3 nœuds honnêtes) | consensus atteint | consensus atteint |
| n = 4, 2 nœuds byzantins (hors limite 3f+1) | échec attendu | échec attendu |

Avec n = 4 et un seul byzantin, les 3 nœuds honnêtes suffisent toujours à atteindre les seuils : le consensus est donc toujours atteint, quel que soit le vote du nœud byzantin.

*Ajouter ici des captures d'écran de la sortie console et de Mongo Express (collection `blocks`, champ `committed: true`).*

## 8. Limites

- Simulation séquentielle dans un seul processus : pas de vrais nœuds, pas de réseau, pas de latence.
- Un seul tour de consensus, sans changement de vue (PBFT) ni nouveau round (Tendermint).
- Comportement byzantin limité à un vote aléatoire d'un nœud fixe.
- Pas de signatures ni de vérification cryptographique des messages.
- La collection `messages` n'est pas encore alimentée.

## 9. Perspectives

- Paramétrer `n` et `f` et mesurer le taux de réussite sur plusieurs exécutions.
- Enregistrer chaque vote dans la collection `messages`.
- Simuler la défaillance du primaire et le changement de vue.

## 10. Références

1. L. Lamport, R. Shostak, M. Pease, « The Byzantine Generals Problem », *ACM TOPLAS*, vol. 4, no. 3, 1982.
2. M. Castro, B. Liskov, « Practical Byzantine Fault Tolerance », *OSDI*, 1999.
3. E. Buchman, J. Kwon, Z. Milosevic, « The latest gossip on BFT consensus », arXiv:1807.04938, 2018.

## 11. Licence

MIT (voir le fichier `LICENSE`).
