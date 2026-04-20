# Application de Planification d'Itinéraire — Perpignan

Application web de **planification d'itinéraire en transport en commun** pour la ville de Perpignan. Basée sur les données GTFS officielles, elle calcule le trajet optimal entre deux arrêts en minimisant les changements de ligne.

> Thème : *L'âme de Perpignan* — l'application met également en avant le patrimoine culturel de la ville (Castillet, château, cathédrale).

---

## Aperçu

L'utilisateur saisit un arrêt de départ et un arrêt d'arrivée. L'application calcule le chemin optimal à travers le réseau de transports de Perpignan, avec la possibilité de :
- **Passer par des arrêts intermédiaires** obligatoires
- **Éviter des arrêts** fermés ou indésirables

---

## Stack technique

| Couche | Technologie |
|--------|-------------|
| Backend | C++17 + [Crow](https://github.com/CrowCpp/Crow) (serveur HTTP) |
| Données | SQLite3 + GTFS (General Transit Feed Specification) |
| Frontend | HTML5 + CSS3 + JavaScript (vanilla) |
| Build | GNU Make + g++ |

---

## Fonctionnalités

- Recherche d'itinéraire entre deux arrêts du réseau Perpignan
- Passage par des arrêts intermédiaires imposés
- Exclusion d'arrêts indésirables
- Minimisation des changements de ligne (algorithme BFS avec priorité)
- Interface web responsive avec affichage animé du trajet
- Base de données GTFS complète (~400 arrêts, millions d'entrées)
- API REST JSON (`/stations`, `/route`)
- Suite de tests automatisés (50 trajets aléatoires)

---

## Architecture

```
itineraire-perpignan/
├── makefile
├── main_test.cpp              # Suite de tests (50 trajets aléatoires)
├── src/
│   ├── main.cpp               # Serveur Crow — routes HTTP, chargement BDD
│   ├── database-handler.cpp   # Chargement GTFS → graphe (arrêts, connexions)
│   └── graph.cpp              # Algorithme de recherche de chemin (BFS modifié)
├── include/
│   ├── database-handler.h
│   └── graph.h
├── public/
│   ├── index.html             # Interface utilisateur (SPA)
│   ├── script.js              # Logique frontend
│   ├── style.css
│   └── images/                # Images du patrimoine perpignanais
└── database/
    ├── tras.db                # Base SQLite3 compilée (25 MB)
    ├── perpignan.gtfs.zip     # Données GTFS source (3.8 MB)
    └── gtfs_tables_perp.sql   # Schéma SQL des tables GTFS
```

---

## Algorithme de recherche

Le graphe est construit depuis les données `stop_times` GTFS :
- Chaque arrêt est un nœud
- Deux arrêts consécutifs sur un même trip sont reliés par une arête étiquetée avec l'ID de ligne
- L'algorithme **BFS avec file de priorité** minimise le nombre de changements de ligne

**Fonctions principales :**

```cpp
// Chemin direct entre deux arrêts
GraphProcessor::findPath(depart, arrivee, graph)

// Chemin avec arrêts intermédiaires imposés
GraphProcessor::findPathWithIntermediates(depart, arrivee, intermediates, graph)

// Graphe modifié avec arrêts supprimés
GraphProcessor::createModifiedGraph(graph, stationsToAvoid)
```

---

## API REST

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET` | `/stations` | Liste JSON de tous les arrêts |
| `GET` | `/route` | Calcule un itinéraire |

### Paramètres de `/route`

| Paramètre | Obligatoire | Description |
|-----------|-------------|-------------|
| `depart` | Oui | ID de l'arrêt de départ |
| `arrivee` | Oui | ID de l'arrêt d'arrivée |
| `intermediaires` | Non | IDs séparés par virgule |
| `eviter` | Non | IDs d'arrêts à exclure, séparés par virgule |

**Exemple de réponse :**
```json
{
  "path": ["0:StopA", "0:StopB", "0:StopC"],
  "lines": ["L1", "L1", "L2"],
  "names": ["Arrêt A", "Arrêt B", "Arrêt C"]
}
```

---

## Données GTFS

Données GTFS officielles de Perpignan Méditerranée Métropole.

| Fichier | Contenu |
|---------|---------|
| `stops.txt` | ~400 arrêts avec coordonnées GPS |
| `stop_times.txt` | Horaires de passage (~11 MB) |
| `trips.txt` | Trajets des lignes |
| `routes.txt` | Lignes du réseau |
| `calendar.txt` | Calendriers de service |
| `shapes.txt` | Tracé géographique des lignes (~11 MB) |

---

## Prérequis

```bash
# Ubuntu / Debian
sudo apt install g++ make libsqlite3-dev cmake git

# macOS
brew install sqlite3 cmake
xcode-select --install
```

---

## Installation & Lancement

### 1. Cloner le repo

```bash
git clone https://github.com/fvlekk/itineraire-perpignan.git
cd itineraire-perpignan
```

### 2. Installer Crow

```bash
git clone https://github.com/CrowCpp/Crow.git
cd Crow && mkdir build && cd build
cmake .. && make
cd ../../
```

### 3. Compiler

```bash
mkdir -p obj
make          # Compilation complète (recommandé)
# ou
make quick    # Compilation rapide (un seul fichier source)
```

### 4. Lancer le serveur

```bash
./transport_api
# → http://localhost:8080
```

### Nettoyer

```bash
make clean
```

---

## Tests

```bash
# Compiler les tests (après make principal)
g++ main_test.cpp obj/database-handler.o obj/graph.o -o test_runner -lsqlite3

# Lancer (génère resultat.txt avec 50 trajets aléatoires)
./test_runner
```

---

## Déploiement

### Local (Linux / macOS / WSL)

Suivre les étapes d'installation ci-dessus.

### Via Docker

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y g++ make libsqlite3-dev cmake git
WORKDIR /app
COPY . .
RUN git clone https://github.com/CrowCpp/Crow.git && \
    cd Crow && mkdir build && cd build && cmake .. && make && cd ../..
RUN mkdir -p obj && make
EXPOSE 8080
CMD ["./transport_api"]
```

```bash
docker build -t itineraire-perpignan .
docker run -p 8080:8080 itineraire-perpignan
```

### Sur un serveur Linux (systemd)

```ini
# /etc/systemd/system/itineraire.service
[Unit]
Description=Itineraire Perpignan API
After=network.target

[Service]
WorkingDirectory=/opt/itineraire-perpignan
ExecStart=/opt/itineraire-perpignan/transport_api
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable itineraire && sudo systemctl start itineraire
```

### Compatibilité

| Environnement | Compatible |
|---------------|------------|
| Linux natif | Oui |
| macOS | Oui |
| WSL2 (Windows) | Oui |
| Docker | Oui |
| Windows natif | Non (dépendances POSIX) |

---

## Licence

Ce projet est distribué sous licence [MIT](LICENSE).
