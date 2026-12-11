# Architecture
```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API]
  A -->|Commandes valides| DB[(Stockage des commandes)]
  A -->|Journaux JSON| L[Logs]
```

## Exploitation

### Démarrer l'API
```bash
uvicorn app.main:app --reload
```

### Vérifier la santé
```bash
curl localhost:8000/health
```
Réponse attendue :
```json
{"status": "ok", "paused": false}
```

### Si l'API répond 503
Le pipeline est en pause. Pour le relancer, dans Swagger :
- route `POST /admin/pause/{state}` → Try it out
- mettre `state` à `false` → Execute

## Traitement batch
Le job Spark applique les mêmes règles qualité (`app/transform.py`) au fichier `orders.jsonl`.

```mermaid
flowchart LR
  D["Driver (spark-submit)"] -->|soumet| M
  subgraph cluster["Cluster Spark"]
    M["Master :7077"] --> W1["Worker 1"]
    M --> W2["Worker 2"]
  end
```

Commande de soumission :
```bash
docker compose exec spark-master /opt/spark/bin/spark-submit \
  --master spark://spark-master:7077 \
  --py-files /build/orders_app.zip \
  /jobs/orders_batch.py --input /data/orders.jsonl --job-id tp2
```

## Vue d'ensemble
L'API (temps réel) et le job Spark (batch) appliquent les mêmes règles qualité : une commande est jugée de la même façon, quel que soit le chemin.

```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API<br/>app/main.py]
  F[(Historique<br/>orders.jsonl)] -->|lit| S[Job Spark<br/>jobs/orders_batch.py]
  A -->|appelle| R[Règles qualité<br/>app/transform.py]
  S -->|appelle| R
  A -->|enregistre| DB[(Stockage des commandes)]
  S -->|affiche| RES[Bilan RESULT<br/>total, valides, rejets]
```