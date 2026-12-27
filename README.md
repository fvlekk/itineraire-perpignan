# Itinéraires Perpignan

Application web qui trouve, entre deux arrêts de bus de Perpignan, le trajet avec **le moins de changements de ligne**. Le moteur de recherche et le serveur sont en C++, les données viennent du réseau au format GTFS.

![Recherche entre la Cité Universitaire et la Gare TGV](docs/recherche.jpg)

- Recherche entre deux arrêts parmi 574
- Passage obligatoire par des arrêts intermédiaires
- Arrêts à éviter (fermés ou indésirables)
- API JSON et interface web, qui présente aussi le patrimoine de la ville

## Comment ça marche

```mermaid
flowchart LR
  A[(GTFS dans SQLite)] --> B[database-handler<br>construit le graphe]
  B --> C[graph<br>recherche de chemin]
  C --> D[Serveur Crow<br>API JSON]
  D --> E[Interface web]
```

Chaque arrêt est un nœud. Deux arrêts consécutifs d'un même trajet sont reliés, dans les deux sens, par une arête qui porte le nom de la ligne.

La recherche utilise une **file de priorité triée par nombre de changements de ligne**, dans l'esprit de Dijkstra : les états explorés sont des couples (arrêt, ligne), et le premier qui atteint la destination est celui qui demande le moins de changements. Le critère est le nombre de changements, pas la durée du trajet.

| Fonction (`src/graph.cpp`) | Rôle |
|---|---|
| `findPath` | Chemin entre deux arrêts |
| `findPathWithIntermediates` | Chemin qui passe par des arrêts imposés |
| `createModifiedGraph` | Graphe sans les arrêts à éviter |

## Lancer le projet

Il faut `g++`, `make`, SQLite, Asio et [Crow](https://github.com/CrowCpp/Crow) (seuls ses en-têtes servent, rien à compiler).

```bash
sudo apt install g++ make libsqlite3-dev libasio-dev     # Ubuntu / Debian
git clone https://github.com/fvlekk/itineraire-perpignan.git
cd itineraire-perpignan
git clone --depth 1 https://github.com/CrowCpp/Crow.git
make
./transport_api          # http://localhost:8080
```

## API

| Route | Réponse |
|---|---|
| `GET /stations` | Tous les arrêts (`id`, `name`) |
| `GET /route` | Le trajet, arrêt par arrêt |

| Paramètre de `/route` | Obligatoire | Description |
|---|---|---|
| `start` | oui | Identifiant de l'arrêt de départ |
| `end` | oui | Identifiant de l'arrêt d'arrivée |
| `intermediaires` | non | Identifiants séparés par des virgules |
| `eviter` | non | Identifiants séparés par des virgules |

```bash
curl "http://localhost:8080/route?start=0:PEcast&end=0:PEgare"
```

```json
{"path": [
  {"station": "0:PEcast", "stationName": "Castillet", "ligne": ""},
  {"station": "0:PEpass", "stationName": "Passerelle", "ligne": "4"},
  {"station": "0:PEvaub", "stationName": "Vauban", "ligne": "4"}
]}
```

<sub>Réponse raccourcie.</sub>

## Données

| Table | Lignes |
|---|---|
| `stops` | 1 646, dont 574 utilisés par l'application (identifiants en `0:`) |
| `routes` | 43 |
| `trips` | 6 091 |
| `stop_times` | 171 432 |
| `shapes` | 229 725 |

La base compilée est `database/tras.db`, l'archive source `database/perpignan.gtfs.zip`.

## Tests

`main_test.cpp` calcule 50 trajets aléatoires et écrit le résultat dans `resultat.txt`.

```bash
g++ main_test.cpp obj/database-handler.o obj/graph.o -o test_runner -lsqlite3
./test_runner
```

## Licence

[MIT](LICENSE)
