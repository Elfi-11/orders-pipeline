# orders-pipeline

## 1. Objectif et responsable
<!-- Que fait ce pipeline, en une phrase ? Qui contacter en cas de problème ? -->
Ce pipeline valide et nettoie des commandes, en temps réel via une API et en batch via un job Spark. Les deux chemins appliquent les mêmes règles qualité (`app/transform.py`).

**Responsables :** Prénom NOM 1, Prénom NOM 2 (binôme). Contact : ouvrir une issue sur le dépôt GitHub.

## 2. Sources, destinations, fréquence
<!-- D'où viennent les données ? Où vont-elles ? À quel rythme ? -->
| | Temps réel | Batch |
|---|---|---|
| **Source** | clients qui appellent `POST /orders` | fichier d'historique `orders.jsonl` |
| **Traitement** | API FastAPI (`app/main.py`) | job Spark (`jobs/orders_batch.py`) |
| **Destination** | commandes valides enregistrées dans le stockage de l'API, journaux JSON | bilan `RESULT` : total, valides, rejets par motif |
| **Fréquence** | à chaque commande reçue | à la demande, par `spark-submit` |

Schéma complet : [docs/architecture.md](docs/architecture.md).

## 3. Contrat de données et règles qualité
<!-- Quels champs sont attendus ? Pourquoi une commande est-elle rejetée ? Renvoyer vers docs/index.md -->
Une commande contient un `order_id`, un `customer_id`, une `currency` et une liste `items`. Chaque ligne de `items` a un `sku`, une `qty` et un `unit_price`.

Exemples de rejets (réponse **422**, avec le motif) : commande sans ligne, devise inconnue, quantité nulle.

Le contrat complet (champs, types, valeurs par défaut) et la liste exhaustive des règles de rejet sont dans [docs/index.md](docs/index.md). Le contrat OpenAPI est consultable sur `/docs` quand l'API tourne.

## 4. Lancer, tester, déployer
<!-- Quelles commandes pour démarrer l'API, lancer les tests, construire la documentation ? -->
```bash
pip install -r requirements-dev.txt                  # dépendances
uvicorn app.main:app --reload                        # API sur le port 8000 (Swagger : /docs)
pytest -q && ruff check .                            # tests et linter
mkdocs serve -a 0.0.0.0:8001                         # portail de documentation
mkdocs build --strict                                # vérification de la doc
docker compose up -d                                 # plateforme complète : API + cluster Spark
```
Soumission du job Spark : voir [docs/architecture.md](docs/architecture.md).

## 5. Exploitation
<!-- Comment vérifier que tout va bien ? Que faire si une alerte se déclenche ? Renvoyer vers docs/architecture.md -->
- **Santé :** `GET /health` doit répondre 200.
- **Réponse 503 :** le pipeline est en pause. Vérifier la cause dans les journaux, puis relancer avec `POST /admin/pause/false`.
- **Taux de 422 anormal :** lire les motifs de rejet dans les journaux JSON. Le problème vient sans doute d'un client ou d'une source, pas de l'API.
- **Port 8000 déjà pris :** `pkill -f uvicorn` ou `docker compose down`.

Procédure détaillée : section *Exploitation* de [docs/architecture.md](docs/architecture.md).