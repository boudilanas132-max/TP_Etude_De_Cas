# TP : comparaison de trois implémentations REST

Nom : ...

## 1. Code des variantes

Les trois variantes ont les mêmes endpoints et les mêmes mappings.

- `variante-a-jersey/` : Jersey (JAX-RS) + Hibernate
- `variante-c-restcontroller/` : Spring Boot + `@RestController`
- `variante-d-data-rest/` : Spring Boot + Spring Data REST

Endpoints :

- Catégories : GET (liste et par id), POST, PUT, DELETE sur `/categories`
- Items : GET (liste, par id, par `categoryId`), POST, PUT, DELETE sur `/items`
- Relation : `GET /categories/{id}/items`

## 2. Fichiers JMeter

Dans le dossier `jmeter/` :

- Scénarios : `read-heavy.jmx`, `join-filter.jmx`, `mixed.jmx`, `heavy-body.jmx`
- Ids : `categories_ids.csv`, `items_ids.csv`
- Payloads : `payloads_1k.csv`, `payloads_5k.csv`

## 3. Dashboards, exports et captures

- `dashboards/` : dashboards Grafana (JVM et JMeter)
- `resultats/csv/` : exports CSV
- `resultats/captures/` : captures d'écran

## 4. Tableaux et analyse

### T0 : configuration

| Élément | Valeur |
|---|---|
| Machine (CPU, cœurs, RAM) | |
| OS / Kernel | |
| Java | |
| Docker / Compose | |
| PostgreSQL | |
| JMeter | |
| Prometheus / Grafana / InfluxDB | |
| JVM (Xms/Xmx, GC) | |
| HikariCP (min/max/timeout) | |

### T1 : scénarios

| Scénario | Mix | Threads | Ramp-up | Durée/palier | Payload |
|---|---|---|---|---|---|
| READ-heavy | 50 % liste items, 20 % items par catégorie, 20 % catégorie → items, 10 % liste catégories | 50→100→200 | 60 s | 10 min | – |
| JOIN-filter | 70 % `items?categoryId`, 30 % item par id | 60→120 | 60 s | 8 min | – |
| MIXED | GET/POST/PUT/DELETE sur items et catégories | 50→100 | 60 s | 10 min | 1 Ko |
| HEAVY-body | POST/PUT items | 30→60 | 60 s | 8 min | 5 Ko |

### T2 : résultats JMeter

| Scénario | Mesure | A : Jersey | C : RestController | D : Data REST |
|---|---|---|---|---|
| READ-heavy | RPS | | | |
| READ-heavy | p50 (ms) | | | |
| READ-heavy | p95 (ms) | | | |
| READ-heavy | p99 (ms) | | | |
| READ-heavy | Err % | | | |
| JOIN-filter | RPS | | | |
| JOIN-filter | p50 (ms) | | | |
| JOIN-filter | p95 (ms) | | | |
| JOIN-filter | p99 (ms) | | | |
| JOIN-filter | Err % | | | |
| MIXED | RPS | | | |
| MIXED | p50 (ms) | | | |
| MIXED | p95 (ms) | | | |
| MIXED | p99 (ms) | | | |
| MIXED | Err % | | | |
| HEAVY-body | RPS | | | |
| HEAVY-body | p50 (ms) | | | |
| HEAVY-body | p95 (ms) | | | |
| HEAVY-body | p99 (ms) | | | |
| HEAVY-body | Err % | | | |

### T3 : ressources JVM

| Variante | CPU % moy/pic | Heap Mo moy/pic | GC ms/s moy/pic | Threads moy/pic | Hikari actifs/max |
|---|---|---|---|---|---|
| A | | | | | |
| C | | | | | |
| D | | | | | |

### T4 : détails par endpoint (JOIN-filter)

| Endpoint | Variante | RPS | p95 (ms) | Err % | Observations |
|---|---|---|---|---|---|
| `GET /items?categoryId=` | A | | | | |
| `GET /items?categoryId=` | C | | | | |
| `GET /items?categoryId=` | D | | | | |
| `GET /categories/{id}/items` | A | | | | |
| `GET /categories/{id}/items` | C | | | | |
| `GET /categories/{id}/items` | D | | | | |

### T5 : détails par endpoint (MIXED)

| Endpoint | Variante | RPS | p95 (ms) | Err % | Observations |
|---|---|---|---|---|---|
| `GET /items` | A | | | | |
| `GET /items` | C | | | | |
| `GET /items` | D | | | | |
| `POST /items` | A | | | | |
| `POST /items` | C | | | | |
| `POST /items` | D | | | | |
| `PUT /items/{id}` | A | | | | |
| `PUT /items/{id}` | C | | | | |
| `PUT /items/{id}` | D | | | | |
| `DELETE /items/{id}` | A | | | | |
| `DELETE /items/{id}` | C | | | | |
| `DELETE /items/{id}` | D | | | | |
| `GET /categories` | A | | | | |
| `GET /categories` | C | | | | |
| `GET /categories` | D | | | | |
| `POST /categories` | A | | | | |
| `POST /categories` | C | | | | |
| `POST /categories` | D | | | | |

### T6 : incidents

| Run | Variante | Type d'erreur | % | Cause probable | Action corrective |
|---|---|---|---|---|---|
| | | | | | |

### T7 : synthèse

| Critère | Meilleure variante | Écart | Commentaires |
|---|---|---|---|
| Débit global (RPS) | | | |
| Latence p95 | | | |
| Stabilité (erreurs) | | | |
| Empreinte CPU/RAM | | | |
| Facilité d'exposition relationnelle | | | |

### Analyse

- Impact des JOIN : ...
- Pagination relationnelle : ...
- Format HAL : ...

## 5. Recommandations d'usage

- Lecture relationnelle : je recommande la variante ... car ...
- Forte écriture : je recommande la variante ... car ...
- Exposition rapide d'un CRUD : je recommande la variante D, car Spring Data REST génère les routes CRUD à partir des repositories.
