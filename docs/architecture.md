# Architecture

```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API]
  %% TP1 : ajoutez 2 lignes : le stockage des commandes valides et les journaux JSON.
  A -->|Commandes valides| DB[(Stockage des commandes)]
  A -->|Journaux JSON| L[Logs]
```

## Exploitation
<!-- TP1 : démarrer l'API, vérifier sa santé, que faire si elle répond 503 (pipeline en pause). -->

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