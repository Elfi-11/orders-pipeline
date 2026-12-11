# orders-pipeline

<!-- TP1 : complétez chaque section à partir du code (app/main.py, app/transform.py) et de Swagger (/docs). -->

## Contrat de données
<!-- Tableau : champ, type, règle. Source : classes OrderIn et Item dans app/main.py -->

| Champ | Type | Règle / Description |
|---|---|---|
| `order_id` | `string` | Identifiant de la commande (obligatoire) |
| `customer_id` | `string` | Identifiant du client (obligatoire) |
| `currency` | `string` | Devise de la commande (facultatif, valeur par défaut : EUR) |
| `items` | `list[Item]` | Liste des articles composant la commande |

### Détail d'un article (`Item`)

| Champ | Type | Règle / Description |
|---|---|---|
| `sku` | `string` | Référence de l'article (obligatoire) |
| `qty` | `int` | Quantité commandée (obligatoire) |
| `unit_price` | `float` | Prix unitaire de l'article (obligatoire) |


## Exemple de requête
<!-- Commande curl d'une commande valide. Source : Swagger, POST /orders, "Try it out" -->
<!-- Requête 1 valide -->
```bash
curl -X POST localhost:8000/orders \
  -H 'Content-Type: application/json' \
  -d '{
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "items": [{"sku": "SKU-001", "qty": 10, "unit_price": 19.9}]
}'
```

<!-- Requête 2 invalide -->
```bash
curl -X POST localhost:8000/orders \
  -H 'Content-Type: application/json' \
  -d '{
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "items": [{"sku": "SKU-001", "qty": 0, "unit_price": 19.9}]
}'
```

<!-- Requête 3 invalide -->
```bash
curl -X POST localhost:8000/orders \
  -H 'Content-Type: application/json' \
  -d '{
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "items": [{"sku": "SKU-001", "qty": 1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000, "unit_price": 19.9}]
}'
```

<!-- Requête 4 serveur en pause -->
```bash
curl -X POST localhost:8000/admin/pause/true    # mettre en pause
curl -X POST localhost:8000/orders \
  -H 'Content-Type: application/json' \
  -d '{"order_id": "ORD-1001", "customer_id": "CUST-42", "items": [{"sku": "SKU-001", "qty": 10, "unit_price": 19.9}]}'
curl -X POST localhost:8000/admin/pause/false   # enlever la pause
```


## Réponses
<!-- Codes 201, 422, 503 et leur signification. Source : fonction ingest() dans app/main.py -->
<!-- Requête 1 valide -->
**201** = success, la requête a réussi et la commande est enregistrée
```json
{
  "job_id": "5eb9c2fe-a327-40a6-92e9-5717a2ca40ad",
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "total": 199,
  "items_count": 1
}
```

<!-- Requête 2 invalide -->
**422** = Unprocessable Entity : les données envoyées ne respectent pas le format ou les règles de validation attendues par l'API.
```json
{
  "detail": "quantité ou prix invalide"
}
```

<!-- Requête 3 invalide -->
**500** = Internal Server Error : une erreur interne est survenue côté serveur lors du traitement de la requête.
```
Internal Server Error
```

<!-- Requête 4 serveur en pause -->
**503** = Service Unavailable : le pipeline est en pause et ne peut pas traiter la requête.
```json
{
  "detail": "pipeline en pause"
}
```

## Règles de rejet
<!-- Une ligne par règle. Source : fonction clean_order() dans app/transform.py -->
- **Règle 1 :** une commande contient au moins une ligne → `commande sans ligne`
- **Règle 2 :** chaque ligne a une quantité positive et un prix positif ou nul → `quantité ou prix invalide`
- **Règle 3 :** la devise fait partie des devises acceptées → `devise non supportée : {currency}`