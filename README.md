# orders-pipeline By Marina Estanco Master EISI EID 

## 1. Objectif et responsable
<!-- Que fait ce pipeline, en une phrase ? Qui contacter en cas de problème ? -->
Ce pipeline reçoit des commandes, les valide avec des règles qualité et enregistre les commandes valides.

**Responsables :** Estanco Marina

## 2. Sources, destinations, fréquence
<!-- D'où viennent les données ? Où vont-elles ? À quel rythme ? -->
- **Sources :** les clients via l'API (`POST /orders`), et un fichier d'historique `orders.jsonl` traité par un job Spark.
- **Destinations :** les commandes valides sont enregistrées dans un stockage, et les journaux sont écrits au format JSON.
- **Fréquence :** en temps réel pour l'API, à la demande pour le job Spark.

## 3. Contrat de données et règles qualité
<!-- Quels champs sont attendus ? Pourquoi une commande est-elle rejetée ? Renvoyer vers docs/index.md -->
Une commande contient `order_id`, `customer_id`, `currency` et une liste `items`.
Elle est rejetée (code 422) si elle n'a aucune ligne, si une quantité ou un prix est invalide, ou si la devise n'est pas supportée.

Détail : [docs/index.md](docs/index.md)

## 4. Lancer, tester, déployer
<!-- Quelles commandes pour démarrer l'API, lancer les tests, construire la documentation ? -->
```bash
uvicorn app.main:app --reload     # démarrer l'API (Swagger sur /docs)
pytest -q                         # lancer les tests
mkdocs serve -a 0.0.0.0:8001      # voir la documentation
mkdocs build --strict             # vérifier la documentation
```

## 5. Exploitation
<!-- Comment vérifier que tout va bien ? Que faire si une alerte se déclenche ? Renvoyer vers docs/architecture.md -->
- Vérifier la santé : `curl localhost:8000/health` doit renvoyer `"status": "ok"`.
- Si l'API répond 503 : le pipeline est en pause, le relancer avec `POST /admin/pause/false`.

Détail : [docs/architecture.md](docs/architecture.md)
