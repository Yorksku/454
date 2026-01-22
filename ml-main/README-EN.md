# ML Transaction Classification Service

Your task is to package an ML model in a Docker container and deploy a REST API for classifying banking transactions by categories (MCC codes).

---

## What You Need to Do

Banking terminals often have incorrect MCC codes (Merchant Category Code). Your task is to **predict the correct category** based on transaction and receipt data.

You must:

1. **Train a model** — on the provided dataset
2. **Package in Docker** — `docker build && docker run` and the service works
3. **Deploy REST API** — accept transactions, return predictions
4. **Meet constraints** — response time and resource limits

---

## Business Context

**MCC (Merchant Category Code)** — a four-digit code for merchant category:

| MCC | Category |
|-----|----------|
| 5411 | Grocery Stores |
| 5462 | Bakeries |
| 5812 | Restaurants |
| 5814 | Fast Food |
| 5651 | Clothing Stores |
| 5699 | Accessories |
| 5311 | Department Stores |
| 5732 | Electronics |
| 5912 | Pharmacies |
| 5977 | Cosmetics |
| 5261 | Hardware Stores |
| 5995 | Pet Stores |
| 5941 | Sporting Goods |
| 5942 | Book Stores |
| 5945 | Toy Stores |

There are **15 categories** in total in the dataset.

---

## Input Data

For each transaction you receive:

```json
{
  "transaction_id": "TX00001116",
  "terminal_name": "STORE001",
  "terminal_description": "common common common thing",
  "city": "NYC",
  "amount": 272.80,
  "items": [
    {"name": "basic loyalty", "price": 58.20},
    {"name": "Bringiong item lifes", "price": 28.99},
    {"name": "regular item basic item", "price": 56.91}
  ]
}
```

**Data characteristics (you need to handle):**
- `terminal_name` — may be generic (STORE001, SHOP003, etc.)
- `terminal_description` — may contain typos and non-obvious wording
- `items[].name` — item names may contain typos and non-standard wording
- Data is in English
- Text contains noise (typos, non-standard wording)

---

## Technical Requirements

### What You Submit

```
solution/
├── Dockerfile            # Entry point — build and run the service
├── model/                # Model weights
└── requirements.txt      # Dependencies (if Python)
```

### Running

> **Important:** commit your model training script (notebook or `train.py`) to `solution/` — it is required for reproducibility, verification, and plagiarism checks.

```bash
docker build -f solution/Dockerfile -t mcc-classifier .
docker run -p 8080:8080 mcc-classifier
```

### Port

The service **must** listen on port **8080**.

The checker will access your container at `http://localhost:8080`.

Your `Dockerfile` must include:
```dockerfile
EXPOSE 8080
```

### Constraints

| Parameter | Limit |
|-----------|-------|
| Startup time | < 60 seconds until `/health` is ready |
| Memory | < 8 GB |
| CPU | 4 cores |
| GPU | ❌ None |
| `/predict` response time | < 200ms (p95) |
| `/predict/batch` response time (100 items) | < 5 seconds |

---

## API Contract

> 📄 **OpenAPI specification:** Full API description in OpenAPI 3.0 format — see [`openapi.yml`](openapi.yml).

### 1. Health Check — 5 points

`GET /health`

**Response (200 OK):**
```json
{
  "status": "ok"
}
```

The service should return `200` only when the model is loaded and ready for inference.

> Without a working `/health`, testing will not start!

---

### 2. Transaction Classification — 10 points

`POST /predict`

**Request:**
```json
{
  "transaction_id": "TX00001116",
  "terminal_name": "STORE001",
  "terminal_description": "common common common thing",
  "city": "NYC",
  "amount": 272.80,
  "items": [
    {"name": "basic loyalty", "price": 58.20},
    {"name": "Bringiong item lifes", "price": 28.99},
    {"name": "regular item basic item", "price": 56.91}
  ]
}
```

**Response (200 OK):**
```json
{
  "transaction_id": "tx_123",
  "predicted_mcc": 5912,
  "confidence": 0.89
}
```

**Response codes:**
- `200` — success
- `400` — invalid JSON or missing required fields
- `503` — model not ready

**Points:**
- Returns correct response: **10 points**
- Model quality: see "Model Quality Assessment" section (25 points separately)

---

### 3. Batch Classification — 20 points

`POST /predict/batch`

**Request:**
```json
{
  "transactions": [
    {
      "transaction_id": "TX00001116",
      "terminal_name": "STORE001",
      "terminal_description": "common common common thing",
      "city": "NYC",
      "amount": 272.80,
      "items": [
        {"name": "basic loyalty", "price": 58.20},
        {"name": "Bringiong item lifes", "price": 28.99}
      ]
    },
    {
      "transaction_id": "TX00000259",
      "terminal_name": "PLAZA003",
      "terminal_description": "Unhuriried pitez, cozy usrroundings",
      "city": "LA",
      "amount": 136.96,
      "items": [
        {"name": "Unhurriet beites,", "price": 32.64},
        {"name": "Soavor tiime releaxed", "price": 42.35}
      ]
    }
  ]
}
```

**Response (200 OK):**
```json
{
  "predictions": [
    {"transaction_id": "TX00001116", "predicted_mcc": 5995, "confidence": 0.85},
    {"transaction_id": "TX00000259", "predicted_mcc": 5812, "confidence": 0.82}
  ]
}
```

**Limit:** up to 100 transactions per request.

**Points:**
- Batch works up to 100 items: **20 points**
- For batch speed see "Latency" section

---

### 4. Model Information — 5 points

`GET /model/info`

**Response (200 OK):**
```json
{
  "model_name": "mcc-classifier",
  "model_version": "1.0.0"
}
```

---

## Model Quality Assessment — 25 points

After the deadline, we run your service on a **private test dataset**.

| Metric | Threshold | Points |
|--------|-----------|--------|
| Accuracy | > 0.50 | 5 |
| Accuracy | > 0.65 | +5 |
| Accuracy | > 0.75 | +5 |
| Accuracy | > 0.85 | +5 |
| Accuracy | > 0.90 | +5 |

---

## Service Robustness — 10 points

We check that the service doesn't crash on bad data:

| Case | Points |
|------|-------|
| Empty `items` (no items) | 2 |
| Empty `terminal_name` and `terminal_description` | 2 |
| Very long strings (10,000 characters) | 2 |
| Invalid characters (emojis, hieroglyphs) | 2 |
| Negative amount | 2 |

Expected behavior: return `400 Bad Request` with a clear error **or** return a prediction (model handled it).

**Must not:** crash with 500, hang, or crash.

---

## Latency — 25 points

We measure your service response time:

| Metric | Threshold | Points |
|--------|-----------|--------|
| /predict p95 | < 500ms | 5 |
| /predict p95 | < 200ms | +5 |
| /predict p95 | < 100ms | +5 |
| /predict/batch (100 items) | < 10 sec | 5 |
| /predict/batch (100 items) | < 5 sec | +5 |

---

## Dataset

You are provided (folder `data/`):

```
data/
├── merchants.csv      — merchants (merchant_id, merchant_name, merchant_city)
├── terminals.csv      — terminals (terminal_id, merchant_id, terminal_name, terminal_description, city)
├── customers.csv       — customers (customer_id, customer_segment)
├── transactions.csv   — transactions (transaction_id, terminal_id, customer_id, amount, true_mcc, ...)
├── receipts.csv       — receipt items (transaction_id, item_position, item_name, item_price)
└── mcc_codes.json     — MCC codes reference
```

**Relationships between tables:**

```
merchants.csv          terminals.csv          transactions.csv         receipts.csv
┌──────────────┐       ┌──────────────┐       ┌─────────────────┐      ┌──────────────────┐
│ merchant_id  │◄──────│ merchant_id  │      │ transaction_id  │◄─────│ transaction_id   │
│ merchant_name│       │ terminal_id  │◄─────│ terminal_id     │      │ item_position    │
│ merchant_city│       │ terminal_name│      │ customer_id     │      │ item_name        │
└──────────────┘       │ terminal_desc│      │ amount          │      │ item_price       │
                       │ city         │      │ true_mcc ★      │      └──────────────────┘
                       └──────────────┘      └─────────────────┘
                                              ★ target variable
```

**Table structure:**

`merchants.csv`:
| Field | Type | Description |
|-------|------|-------------|
| merchant_id | string | Unique merchant ID |
| merchant_name | string | Merchant name |
| merchant_city | string | Merchant city |

`terminals.csv`:
| Field | Type | Description |
|-------|------|-------------|
| terminal_id | string | Unique terminal ID |
| merchant_id | string | Merchant ID (for JOIN) |
| terminal_name | string | Terminal name (may be generic) |
| terminal_description | string | Terminal description (with typos/generic words) |
| terminal_city | string | Terminal city |
| terminal_type | string | Terminal type (POS, MOB, KSK, ONL) |
| terminal_serial | string | Serial number |
| terminal_version | string | Terminal version |

`customers.csv`:
| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Unique customer ID |
| customer_segment | string | Customer segment (R, V, N, L) |

`transactions.csv`:
| Field | Type | Description |
|-------|------|-------------|
| transaction_id | string | Unique transaction ID |
| terminal_id | string | Terminal ID (for JOIN) |
| customer_id | string | Customer ID (for JOIN) |
| amount | float | Transaction amount |
| currency | string | Currency (USD, EUR, GBP) |
| transaction_time | string | Transaction time |
| payment_method | string | Payment method (CARD, CASH, MOBILE) |
| item_count | int | Number of items in receipt |
| true_mcc | int | **Target variable** — correct MCC |
| ... | ... | Additional fields (operator_id, device_id, batch_id, etc.) |

`receipts.csv`:
| Field | Type | Description |
|-------|------|-------------|
| transaction_id | string | Transaction ID (for JOIN) |
| item_position | int | Item sequence number (1, 2, 3, ...) |
| item_name | string | Item name (with typos/generic words) |
| item_price | float | Item price |

**Dataset statistics:**
- Transactions: 1500 (100 per category)
- Receipt items: 4476 (average ~3 items per transaction)
- Terminals: 298
- Merchants: 150
- Customers: 500

**Important data characteristics:**

**Data contains noise and typos:**

- **Typos in texts**: "Bringiong", "thraaud speuaks", "wellnezs", "momeitns"
- **Non-standard wording**: "basic", "stuff", "thing", "common", "regular"
- **Terminal names**: may be generic (STORE001, SHOP003, PLAZA003)
- **Item names**: often contain typos and non-standard wording

---

## Local Testing

### 1. Build and Run

```bash
cd solution
docker build -t mcc-classifier .
docker run -p 8080:8080 mcc-classifier
```

### 2. Check Health

```bash
curl http://localhost:8080/health
```

### 3. Send Test Request

```bash
curl -X POST http://localhost:8080/predict \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": "test_1",
    "terminal_name": "STORE001",
    "terminal_description": "common common common thing",
    "city": "NYC",
    "amount": 272.80,
    "items": [
      {"name": "basic loyalty", "price": 58.20},
      {"name": "Bringiong item lifes", "price": 28.99},
      {"name": "regular item basic item", "price": 56.91}
    ]
  }'
```

---

## Common Mistakes

- **Model doesn't load on startup** — check that weights are in the image
- **Crashes on empty fields** — add validation and defaults
- **Doesn't fit in memory** — use lightweight models, quantization
- **Long cold start** — load model on startup, not on first request

---

## Total Points

| Block | Points |
|-------|--------|
| Health Check | 5 |
| /predict | 10 |
| /predict/batch | 20 |
| /model/info | 5 |
| Model Quality | 25 |
| Robustness | 10 |
| Latency | 25 |
| **Total** | **100** |

---

## FAQ

**What programming language?**
Any. Python is recommended, but Go, Rust, Java are fine if you know them.

**Can I use ready-made libraries?**
Yes, any open-source libraries.

**Can I download models from the internet?**
No. All weights must be in the repository.

**What if the model is large?**
Use quantization, distillation, or choose a lighter model. Memory limit is 8 GB.

**Will there be GPU?**
No. CPU only.
