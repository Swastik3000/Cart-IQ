# CartIQ — Real-Time E-Commerce Analytics Pipeline

> A production-grade event-driven analytics platform processing e-commerce events in real time via Apache Kafka, with stream aggregation, dual-write persistence, and a live React dashboard.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CartIQ System                               │
│                                                                     │
│  ┌──────────────┐     ┌──────────────┐     ┌─────────────────────┐ │
│  │  Simulator   │────▶│ Ingestion API│────▶│   Apache Kafka      │ │
│  │  (50 threads)│     │  FastAPI     │     │  cartiq_events      │ │
│  │  ~38 eps     │     │  port 8001   │     │  topic              │ │
│  └──────────────┘     └──────────────┘     └──────────┬──────────┘ │
│                                                        │            │
│                                            ┌───────────▼──────────┐ │
│                                            │  Stream Processor    │ │
│                                            │  kafka-python        │ │
│                                            │  20-thread pool      │ │
│                                            └──────┬────────┬──────┘ │
│                                                   │        │        │
│                                        ┌──────────▼─┐  ┌───▼──────┐│
│                                        │   Redis    │  │PostgreSQL││
│                                        │ aggregates │  │raw events││
│                                        │ sub-ms read│  │ forever  ││
│                                        └──────┬─────┘  └──────────┘│
│                                               │                     │
│                                    ┌──────────▼──────────┐          │
│                                    │  Analytics API      │          │
│                                    │  FastAPI port 8002  │          │
│                                    │  SSE log streaming  │          │
│                                    └──────────┬──────────┘          │
│                                               │                     │
│                                    ┌──────────▼──────────┐          │
│                                    │  React Dashboard    │          │
│                                    │  port 5173          │          │
│                                    │  polls every 5s     │          │
│                                    └─────────────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Language | Python 3.11 | Typed, modern, async support |
| Ingestion API | FastAPI + Uvicorn | Async, auto docs, 202 Accepted pattern |
| Message Queue | Apache Kafka | Decoupled, durable, industry standard |
| Stream Processor | kafka-python + ThreadPoolExecutor | 20-thread parallel processing |
| Real-time Cache | Redis (ZSET, sorted sets, lists) | Sub-millisecond aggregates |
| Persistence | PostgreSQL + SQLAlchemy | Raw event audit trail, forever |
| Analytics API | FastAPI + SSE | REST + Server-Sent Events for log streaming |
| Dashboard | React 18 + TypeScript + Tailwind + Framer Motion | Glassmorphism UI, live charts |
| Charts | Recharts | Area, bar, donut charts |
| Containerization | Docker + docker-compose | One command to run everything |
| DB Design | Dual-write pattern | Redis for speed, PostgreSQL for durability |

---

## Events Tracked

| Event | Description |
|---|---|
| `product_viewed` | User viewed a product page |
| `cart_added` | Item added to cart |
| `cart_removed` | Item removed from cart |
| `purchase_completed` | Order placed successfully |
| `payment_failed` | Payment declined |

---

## Real-Time Analytics

| Metric | Implementation |
|---|---|
| Total Revenue | Redis `INCRBYFLOAT` — atomic float increment |
| Top Selling Products | Redis Sorted Set `ZINCRBY` — auto-ranked |
| Active Users (5min window) | Redis ZSET with timestamps — sliding window |
| Event Counts | Redis `INCR` per event type |
| Recent Events Feed | Redis List `LPUSH` + `LTRIM` — last 15 |
| Revenue History | Redis List — last 20 data points for chart |

---

## Key Engineering Decisions

### Why Kafka?
Decouples ingestion from processing. If the processor is slow or down, events queue in Kafka — nothing is lost. Ingestion API returns `202 Accepted` immediately without waiting for processing, enabling high throughput.

### Why Dual-Write (Redis + PostgreSQL)?
- **Redis** — fast, real-time. Dashboard reads aggregates in sub-millisecond. But Redis data is volatile — restart clears it.
- **PostgreSQL** — persistent, queryable. Every raw event saved forever. Enables historical queries, audit trails, and replaying events.
- This is the industry standard pattern at Visa, Amex, and Stripe.

### Why Sliding Window for Active Users?
A simple Redis Set with TTL would reset the entire window at once. Instead, each user is stored in a Sorted Set with their timestamp as score. On every read, scores older than 5 minutes are removed (`ZREMRANGEBYSCORE`). This gives an accurate rolling 5-minute count without ever resetting.

### Why 202 Accepted?
Ingestion API returns `202 Accepted` not `200 OK`. This is intentional — the event is received and queued, but not yet processed. Returning 200 would be semantically incorrect. This is how production payment systems work.

### Why 20 Threads in Processor?
Event processing is I/O bound — mostly Redis writes and PostgreSQL inserts. CPU is rarely the bottleneck. 20 threads allows significant parallel throughput on a single consumer without needing multiple Kafka consumer instances.

---

## Performance

| Metric | Value |
|---|---|
| Sustained throughput | ~38 events/sec (local machine) |
| Peak throughput | ~90 events/sec |
| Queue depth at 38 eps | 0 (fully drained) |
| PostgreSQL events stored | 10,000+ per run |
| Redis read latency | < 1ms |
| Dashboard poll interval | 5 seconds |
| Active users window | 5 minutes (sliding) |

---

## Services

| Service | Port | Description |
|---|---|---|
| Ingestion API | 8001 | Receives events, publishes to Kafka |
| Analytics API | 8002 | Reads Redis, serves dashboard data + SSE logs |
| React Dashboard | 5173 | Live charts, KPIs, event feed, infra monitor |
| Kafka | 9092 | Internal · 29092 External (local dev) |
| PostgreSQL | 5432 | Raw event storage |
| Redis | 6379 | Real-time aggregates |

---

## API Reference

### Ingestion API

#### `POST /api/v1/events`
Accepts single event or batch.

```json
{
  "event_type": "purchase_completed",
  "user_id": "user_123",
  "product_id": "prod_456",
  "product_name": "Nike Air Max",
  "price": 4999.99,
  "quantity": 1
}
```

Response:
```json
{ "status": "accepted", "processed": 1, "failed": 0 }
```

---

### Analytics API

#### `GET /api/v1/analytics/dashboard`
Single aggregated endpoint for the dashboard.

```json
{
  "revenue": { "total_revenue": 560182.6, "currency": "INR" },
  "top_products": {
    "products": [{ "product_name": "iPhone 15 Pro", "purchase_count": 142 }]
  },
  "event_counts": {
    "product_viewed": 6331, "cart_added": 1120,
    "purchase_completed": 572, "payment_failed": 234, "total": 8257
  },
  "active_users": { "active_users": 535, "window": "last 5 minutes" },
  "recent_events": [...],
  "revenue_history": [...]
}
```

#### `GET /api/v1/analytics/infra`
Redis + Kafka infrastructure stats.

#### `GET /api/v1/analytics/logs/{service}`
SSE stream of live container logs. `service` = `redis` or `kafka`.

#### `POST /api/v1/analytics/simulator/start`
Start the event simulator via Docker API.

#### `POST /api/v1/analytics/simulator/stop`
Stop the event simulator.

#### `GET /api/v1/analytics/simulator/status`
```json
{ "status": "running", "is_running": true, "eps": 38.2 }
```

---

## Running Locally

### Prerequisites
- Docker + docker-compose
- Node.js 20+

### Start everything

```bash
git clone https://github.com/Swastik3000/Cart-IQ.git
cd cart-iq
docker-compose up --build
```

### Start Dashboard

```bash
cd apps/dashboard
npm install
npm run dev
```

### URLs

| Service | URL |
|---|---|
| Dashboard | http://localhost:5173 |
| Infra Monitor | http://localhost:5173/infra |
| Ingestion API Docs | http://localhost:8001/docs |
| Analytics API Docs | http://localhost:8002/docs |

### Start Simulator via Dashboard
Click the **▶ play button** in the top bar. Events start flowing immediately.

---

## Testing

The project uses a centralized test suite located in the root `tests/` directory.

To run the Python tests, navigate to the specific service directory and use Poetry to execute pytest with the correct configuration:

- **Common Library Tests**:
  ```bash
  cd libs/common
  poetry run pytest -c pyproject.toml ../../tests/common_test/
  ```

- **Ingestion Service Tests**:
  ```bash
  cd apps/ingestion
  poetry run pytest -c pyproject.toml ../../tests/ingestion_test/
  ```

- **Processor Service Tests**:
  ```bash
  cd apps/processor
  poetry run pytest -c pyproject.toml ../../tests/processor_test/
  ```

- **Analytics Service Tests**:
  ```bash
  cd apps/analytics
  poetry run pytest -c pyproject.toml ../../tests/analytics_test/
  ```

- **Simulator Service Tests**:
  ```bash
  cd apps/simulator
  poetry run pytest -c pyproject.toml ../../tests/simulator_test/
  ```

- **React Dashboard Frontend Tests**:
  ```bash
  cd apps/dashboard
  npm test
  ```

---

## Database Schema

```sql
CREATE TABLE events (
    event_id    VARCHAR PRIMARY KEY,
    event_type  VARCHAR NOT NULL,
    user_id     VARCHAR NOT NULL,
    product_id  VARCHAR NOT NULL,
    product_name VARCHAR NOT NULL,
    price       FLOAT NOT NULL,
    quantity    INTEGER NOT NULL DEFAULT 1,
    timestamp   TIMESTAMP,
    extra_data  JSON
);
```

Indexed on `event_type`, `user_id`, `timestamp` for fast analytical queries.

---

## Project Structure

```
cart_iq/
├── .github/                        # CI/CD workflows
│   └── workflows/
│       ├── ci.yml                  # Test pipeline
│       └── deploy.yml              # Build & deploy pipeline
├── apps/                           # Independent microservices
│   ├── analytics/                  # FastAPI read-only REST API
│   │   ├── src/                    # Renamed from app/
│   │   │   ├── main.py
│   │   │   ├── routes.py           # All dashboard & simulator endpoints
│   │   │   ├── schemas.py          # Pydantic response models
│   │   │   ├── config.py
│   │   │   ├── models.py           # Empty models file
│   │   │   └── enums.py            # Legacy/Unused (uses libs/common)
│   │   ├── .dockerignore
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   ├── poetry.lock
│   │   └── pyproject.toml
│   ├── dashboard/                  # React 19 + TypeScript + Vite
│   │   ├── src/
│   │   │   ├── features/
│   │   │   │   ├── analytics/      # DashboardPage, KPICards, ChartsArea, LiveFeed
│   │   │   │   ├── infra/          # InfraPage, LogTerminal
│   │   │   │   └── simulator/      # SimulatorControl
│   │   │   ├── layout/             # Sidebar, TopBar
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── .dockerignore
│   │   ├── Dockerfile              # Multi-stage: Node build → Nginx serve
│   │   ├── index.html
│   │   ├── package.json
│   │   ├── tailwind.config.js
│   │   └── vite.config.ts
│   ├── ingestion/                  # FastAPI HTTP → Kafka gateway
│   │   ├── src/                    # Renamed from app/
│   │   │   ├── main.py
│   │   │   ├── routes.py
│   │   │   ├── kafka_producer.py
│   │   │   └── config.py
│   │   ├── .dockerignore
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   ├── poetry.lock
│   │   └── pyproject.toml
│   ├── processor/                  # Kafka consumer → Redis + PostgreSQL
│   │   ├── src/                    # Renamed from app/
│   │   │   ├── main.py             # 20-thread consumer loop
│   │   │   ├── aggregators.py      # All 6 real-time aggregators
│   │   │   ├── agents.py           # Alt Faust-based consumer (unused)
│   │   │   ├── models.py           # SQLAlchemy Event model
│   │   │   ├── database.py
│   │   │   └── config.py
│   │   ├── .dockerignore
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   ├── poetry.lock
│   │   └── pyproject.toml
│   └── simulator/                  # Batched event traffic generator
│       ├── src/
│       │   └── simulate_events.py  # 5 sender + 15 user journey threads
│       ├── .dockerignore
│       ├── Dockerfile
│       └── pyproject.toml
├── libs/                           # Shared code across Python services
│   └── common/
│       ├── common/
│       │   ├── enums.py            # Shared EventType, RedisKey enums
│       │   └── schemas/
│       │       └── cart_event.py   # Shared CartEvent Pydantic model
│       └── pyproject.toml
├── tests/                          # Centralized monorepo test suites
│   ├── analytics_test/             # Analytics service test cases
│   ├── common_test/                # Shared common library test cases
│   ├── dashboard_test/             # React dashboard test cases
│   ├── ingestion_test/             # Ingestion service test cases
│   ├── processor_test/             # Processor service test cases
│   └── simulator_test/             # Simulator service test cases
├── infra/                          # Infrastructure as Code
│   ├── k8s/
│   │   └── deployment.yaml         # Kubernetes deployment manifests
│   └── terraform/
│       └── main.tf                 # Cloud provisioning skeleton
├── tools/                          # Development utilities
│   └── simulate_events.py          # Local dev event simulator script
├── archive/                        # Legacy/archived assets
│   └── dashboard-old               # Legacy dashboard implementation
├── docs/                           # Project documentation
│   ├── architecture/
│   │   └── CODEBASE_DEEP_DIVE.md   # Full technical reference
│   ├── assets/                     # Dashboard screenshots
│   └── CARTIQ_ROADMAP.md
├── .env.example                    # Root environment variable template
├── .gitignore
├── Makefile                        # Task runner (dev, build, test, clean)
├── README.md
└── docker-compose.yml              # Full local dev stack
```


---

## Resume Line

> *"Built CartIQ, a real-time e-commerce analytics pipeline processing events via Apache Kafka with 20-thread parallel stream processing, dual-write pattern (Redis + PostgreSQL), sliding window active user tracking, SSE log streaming, and a live React dashboard with simulator control via Docker API."*

---

## What This Demonstrates

- **Event-driven architecture** — Kafka decoupling, 202 Accepted pattern
- **Real-time stream processing** — parallel consumer with thread pool
- **Dual-write pattern** — Redis for speed, PostgreSQL for durability
- **Systems thinking** — sliding window, atomic operations, connection pooling
- **Full stack** — Python microservices + React frontend
- **DevOps** — Docker, multi-service orchestration, container management via API
- **Production patterns** — idempotency, retry logic, graceful degradation
