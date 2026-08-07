# Cart-IQ — End-to-End Execution Flow

> Built from the knowledge graph (`graphify-out/graph.json`) + source code analysis.

---

## System Architecture Overview

```mermaid
flowchart TB
    subgraph SIM["Simulator (simulate_events.py)"]
        M["main()"]
        SUJ["simulate_user_journey() x15 threads"]
        BS["batch_sender() x5 threads"]
        Q["event_queue (Thread-safe Queue)"]
        MEV["make_event(event_type, product, user_id)"]
    end

    subgraph ING["Ingestion Service (FastAPI :8001)"]
        IE["POST /api/v1/events - ingest_event()"]
        KP["kafka_producer.py - publish_event()"]
    end

    subgraph KAFKA["Apache Kafka"]
        KT["Topic: cartiq-events"]
        DLQ["Topic: cartiq-events_dlq (Dead Letter Queue)"]
    end

    subgraph PROC["Processor Service"]
        RC["run_consumer()"]
        CC["create_consumer() retries=10"]
        PE["process_event(raw_message) ThreadPoolExecutor x20"]
        AG1["update_event_counts()"]
        AG2["update_active_users()"]
        AG3["update_revenue()"]
        AG4["update_top_products()"]
        AG5["track_recent_events()"]
        AG6["save_to_db()"]
    end

    subgraph STORES["Data Stores"]
        REDIS["Redis\ncartiq:revenue:total\ncartiq:top_products\ncartiq:active_users\ncartiq:events:total\ncartiq:events-type\ncartiq:feed:recent\ncartiq:revenue:history\ncartiq:simulator:eps"]
        PG["PostgreSQL\nevents table (raw event log)"]
    end

    subgraph ANA["Analytics Service (FastAPI :8003)"]
        GD["GET /dashboard"]
        GR["GET /revenue"]
        GTP["GET /top-products"]
        GEC["GET /event-counts"]
        GAU["GET /active-users"]
        GI["GET /infra"]
        GSS["GET /simulator/status"]
        GST["POST /simulator/start+stop"]
        PGQUERY["get_dashboard_from_postgres() asyncpg"]
    end

    subgraph DASH["Dashboard (React/Vite :5173)"]
        DP["DashboardPage.tsx polls every 3s"]
        KPI["KPICards.tsx"]
        CA["ChartsArea.tsx"]
        LF["LiveFeed.tsx"]
        IP["InfraPage.tsx"]
        SC["SimulatorControl.tsx"]
    end

    M -->|"spawn 5 daemon threads"| BS
    M -->|"submit 15 workers"| SUJ
    SUJ --> MEV
    MEV -->|"put(event)"| Q
    Q -->|"get(timeout=1.0)"| BS
    BS -->|"POST JSON batch"| IE

    IE -->|"validate CartEvent schema"| KP
    KP -->|"Kafka produce"| KT

    KT -->|"consume messages"| RC
    CC --> RC
    RC -->|"submit(process_event, msg)"| PE
    PE --> AG1
    PE --> AG2
    PE --> AG3
    PE --> AG4
    PE --> AG5
    PE --> AG6
    AG1 --> REDIS
    AG2 --> REDIS
    AG3 --> REDIS
    AG4 --> REDIS
    AG5 --> REDIS
    AG6 --> PG
    PE -->|"on failure"| DLQ

    REDIS -->|"read aggregates"| GD
    REDIS --> GR
    REDIS --> GTP
    REDIS --> GEC
    REDIS --> GAU
    PG -->|"period queries"| PGQUERY
    PGQUERY --> GD

    GD --> DP
    GR --> DP
    GTP --> DP
    GEC --> DP
    GAU --> DP
    DP --> KPI
    DP --> CA
    DP --> LF
    GI --> IP
    GSS --> SC
    GST --> SC

    BS -->|"redis.set eps"| REDIS
    REDIS -->|"read eps"| GSS
```

---

## Step-by-Step Execution Flow

### 1. Simulator Bootstrap

```mermaid
sequenceDiagram
    participant Main as main()
    participant BS as batch_sender x5
    participant SUJ as simulate_user_journey x15
    participant Q as event_queue

    Main->>BS: threading.Thread(daemon=True).start()
    Note over BS: Waits for events, BATCH_SIZE=10
    Main->>SUJ: executor.submit(simulate_user_journey)
    loop Every user journey iteration
        SUJ->>Q: put make_event product_viewed 100%
        SUJ->>Q: put make_event cart_added 70% chance
        SUJ->>Q: put make_event purchase_completed 49% chance
        SUJ->>Q: put make_event payment_failed 21% chance
    end
```

### 2. Event Probability Tree

```mermaid
flowchart LR
    V["product_viewed\n2-6 views per journey\n100% always"]
    CA["cart_added\n70% chance"]
    PC["purchase_completed\n49% overall"]
    PF["payment_failed\n21% overall"]

    V --> CA
    CA --> PC
    CA --> PF
```

### 3. Ingestion to Kafka Pipeline

```mermaid
sequenceDiagram
    participant SIM as Simulator batch_sender
    participant ING as Ingestion POST /events
    participant VAL as CartEvent Pydantic Schema
    participant KP as kafka_producer.publish_event()
    participant K as Kafka cartiq-events
    participant Redis

    SIM->>ING: POST batch of 10 events
    ING->>VAL: Pydantic validation per event
    VAL-->>ING: valid CartEvent list
    loop For each event
        ING->>KP: await publish_event(event.dict())
        KP->>K: producer.send cartiq-events JSON
    end
    ING-->>SIM: 202 Accepted processed=10 failed=0
    SIM->>Redis: SET cartiq:simulator:eps = 42.3
```

### 4. Processor — Kafka Consumer to Aggregators

```mermaid
sequenceDiagram
    participant K as Kafka
    participant RC as run_consumer()
    participant TP as ThreadPoolExecutor max=20
    participant PE as process_event(msg)
    participant R as Redis
    participant DB as PostgreSQL
    participant DLQ as Dead Letter Queue

    RC->>RC: init_db() create tables if not exist
    RC->>RC: create_consumer(retries=10, delay=5s)
    loop For every Kafka message
        K->>RC: raw message
        RC->>TP: executor.submit(process_event, message)
        TP->>PE: run in worker thread
        PE->>PE: json.loads raw_message.value
        PE->>R: update_event_counts INCR cartiq:events-type
        PE->>R: update_active_users ZADD + ZREMRANGEBYSCORE 5min window
        alt event_type == purchase_completed
            PE->>R: update_revenue INCRBYFLOAT + LPUSH history keep 20
            PE->>R: update_top_products ZINCRBY
        end
        alt event_type in purchase or cart or payment_failed
            PE->>R: track_recent_events LPUSH + LTRIM keep 15
        end
        PE->>DB: save_to_db INSERT INTO events
        Note over PE,DLQ: On ANY exception
        PE->>DLQ: dlq_producer.send cartiq-events_dlq error+payload
    end
```

### 5. Analytics API — Dashboard Data Flow

```mermaid
sequenceDiagram
    participant DASH as Dashboard React
    participant ANA as Analytics GET /dashboard
    participant R as Redis
    participant PG as PostgreSQL

    loop Poll every 3 seconds
        DASH->>ANA: GET /dashboard
        alt No period param - live mode
            ANA->>R: GET revenue_total
            ANA->>R: ZREVRANGE top_products 0 9
            ANA->>R: ZCARD active_users
            ANA->>R: GET event counts all types
            ANA->>R: LRANGE recent_events 0 -1
            ANA->>R: LRANGE revenue_history 0 -1
            R-->>ANA: all aggregates in ms
        else period = today or week or month or year or all
            ANA->>PG: asyncpg queries revenue counts products history
            PG-->>ANA: time-bucketed results
        end
        ANA-->>DASH: DashboardResponse JSON
        DASH->>DASH: Update KPICards + ChartsArea + LiveFeed
    end
```

### 6. Simulator Control via Dashboard UI

```mermaid
sequenceDiagram
    participant SC as SimulatorControl.tsx
    participant ANA as Analytics API
    participant Docker as Docker Daemon
    participant SIM as Simulator Container

    SC->>ANA: GET /simulator/status
    ANA->>Docker: containers.get cart_iq-simulator-1
    ANA->>Redis: GET cartiq:simulator:eps
    ANA-->>SC: status is_running eps

    SC->>ANA: POST /simulator/start
    ANA->>Docker: containers.run cart_iq-simulator detach=True network=cart_iq_default
    Docker->>SIM: Start container
    SIM->>SIM: main() spawns 5 senders + 15 workers

    SC->>ANA: POST /simulator/stop
    ANA->>Docker: container.stop(timeout=5)
```

---

## Redis Keys Reference

| Redis Key | Written By | Read By | Purpose |
|---|---|---|---|
| `cartiq:revenue:total` | `update_revenue()` | `/revenue` | Cumulative purchase revenue |
| `cartiq:revenue:history` | `update_revenue()` | `/dashboard` | Last 20 revenue data points (list) |
| `cartiq:top_products` | `update_top_products()` | `/top-products` | Sorted set: product name → purchase count |
| `cartiq:active_users` | `update_active_users()` | `/active-users` | Sorted set: user_id → last_seen timestamp |
| `cartiq:events:total` | `update_event_counts()` | `/event-counts` | Total event count |
| `cartiq:events:{type}` | `update_event_counts()` | `/event-counts` | Per-type event count |
| `cartiq:feed:recent` | `track_recent_events()` | `/dashboard` | Last 15 feed events (list) |
| `cartiq:simulator:eps` | `batch_sender()` | `/simulator/status` | Events-per-second heartbeat metric |
| `cartiq:reset:timestamp` | `POST /reset` | `GET /session` | Last dashboard reset time |

---

## Key Design Decisions

| Pattern | Why |
|---|---|
| **Batched HTTP posting (BATCH_SIZE=10)** | Reduces HTTP round-trip overhead; 5 concurrent sender threads keep the queue drained |
| **Dead Letter Queue (DLQ)** | Malformed events never crash the consumer — they are routed to `cartiq-events_dlq` for inspection |
| **ThreadPoolExecutor (max=20) in Processor** | Parallelises slow PostgreSQL writes without blocking the main Kafka poll loop |
| **Dual read path in Analytics** | Live Redis (~ms) for real-time polling; PostgreSQL for historical period queries with time bucketing |
| **Sliding 5-minute window for active users** | `ZREMRANGEBYSCORE` on every write and read keeps the set current without a background job |
| **Docker socket control in Analytics** | The Analytics API directly manages the simulator container, avoiding a separate orchestration layer |
