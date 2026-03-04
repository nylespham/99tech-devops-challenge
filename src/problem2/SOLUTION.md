Provide your solution here:

Cloud Infrastructure Architect: (./cloud-breakdown.md)

Since constraints weren’t included in your message, I’ll assume typical ones for this type of interview:

* Cloud-based (AWS assumed for concreteness)
* Millions of users
* Real-time trading
* High availability (no downtime during market hours)
* Cost-conscious
* Multi-region resilience

I’ll design this like I would in a real interview.

---

# 🎯 Scope We’ll Cover

We’ll focus on:

* Spot trading
* Order book + matching engine
* Wallet/balance management
* Market data streaming
* API layer
* High availability & DR
* Scaling strategy

We won’t cover:

* Margin/futures complexity
* Staking/earn products
* NFT marketplace

---

# 🏗 High-Level Architecture Diagram

```text
                     ┌────────────────────┐
                     │  CloudFront (CDN)  │
                     └─────────┬──────────┘
                               │
                     ┌─────────▼──────────┐
                     │  API Gateway / WAF │
                     └─────────┬──────────┘
                               │
                  ┌────────────┼────────────┐
                  │            │            │
         ┌────────▼───┐ ┌──────▼──────┐ ┌──▼──────────┐
         │ Auth Svc   │ │ Order Svc   │ │ Market Data │
         └────────┬───┘ └──────┬──────┘ └────┬────────┘
                  │            │              │
                  │      ┌─────▼──────────────▼─────┐
                  │      │      Kafka Cluster        │
                  │      └─────┬──────────────┬─────┘
                  │            │              │
            ┌─────▼─────┐ ┌────▼─────┐ ┌─────▼────────┐
            │Matching   │ │Settlement │ │Notification  │
            │Engine     │ │Service    │ │Service       │
            └─────┬─────┘ └────┬──────┘ └─────┬────────┘
                  │            │              │
            ┌─────▼─────┐ ┌────▼──────────────▼─────┐
            │ OrderBook │ │ Portfolio / Wallet DB   │
            │ (Memory)  │ │ (Postgres + Redis)      │
            └───────────┘ └─────────────────────────┘
```

---

# 🧩 Core Components & Rationale

---

## 1️⃣ CDN + Edge Layer

**Service Used:**

* Amazon Web Services CloudFront
* AWS WAF

### Why?

* Protect from DDoS
* Cache static content
* Reduce latency globally

### Alternative:

* Cloudflare (often cheaper & better global network)

---

## 2️⃣ API Gateway Layer

Options:

* Managed API Gateway (AWS)
* Or self-managed like Tyk

### Responsibilities:

* Auth validation
* Rate limiting
* API versioning
* Throttling bots

### Why not directly to services?

Because crypto exchanges face:

* Bot storms
* DDoS
* Flash crashes

---

## 3️⃣ Auth Service

* JWT issuance
* 2FA
* KYC validation
* Session management

Store:

* Users in PostgreSQL
* Sessions in Redis

Highly available via:

* Multi-AZ deployment

---

## 4️⃣ Order Service (Stateless)

Responsibilities:

* Validate order
* Check balance
* Publish order event to Kafka

Why stateless?

* Horizontal scaling
* Easy auto-scaling

---

## 5️⃣ Matching Engine (Most Critical)

### Design:

* In-memory order book per trading pair
* Single-threaded per symbol
* Written in Rust/C++

Deployed as:

* Stateful service
* Sharded by symbol

Example:

```
BTCUSDT → Matching Engine A
ETHUSDT → Matching Engine B
```

High availability approach:

* Active + hot standby
* Periodic snapshot to disk
* Replicate via Kafka event stream

---

## 6️⃣ Event Streaming

Use:

* Kafka (self-managed or MSK)

Why?

* Exactly-once event pipeline
* Order → Trade → Settlement

Alternative:

* Pulsar
* Redpanda

---

## 7️⃣ Settlement Service

Triggered by trade events:

* Update balances
* Persist trade history

Strong consistency required:

* ACID DB (Postgres)

---

## 8️⃣ Portfolio / Wallet Service

Stores:

* Available balance
* Locked balance
* Position history

Design:

* PostgreSQL primary + read replicas
* Redis cache for read-heavy endpoints

---

## 9️⃣ Market Data Service

Feeds:

* WebSocket streams
* Real-time order book
* Candlesticks

Uses:

* Redis for hot cache
* Kafka consumer for streaming

Scales horizontally.

---

# 🛡 High Availability Strategy

---

## Multi-AZ Setup

Everything deployed across:

* 3 Availability Zones

Load balancers distribute traffic.

---

## Matching Engine HA

Approach:

* Active + standby per symbol
* WAL (write-ahead log)
* Periodic snapshot
* If active dies:

  * Standby replays log
  * Takes over

Downtime target:
< 1 second per symbol

---

## Database HA

* Postgres with Multi-AZ
* Automatic failover
* Cross-region replica for DR

---

## Kafka HA

* 3+ brokers
* Replication factor = 3
* Min ISR = 2
* NLB to enhance throughout and consistent network connnections

---

# 📈 Scalability Strategy

---

## 1️⃣ Horizontal Scaling

Stateless services:

* API
* Auth
* Order
* Market Data
* Notification

Scale via:

* Kubernetes HPA
* CPU-based or queue-depth-based scaling
* Karpenter to scale out/in worker nodes for applications resources

---

## 2️⃣ Sharding by Trading Pair

Matching engine sharded by symbol.

If traffic grows:

* Split BTCUSDT into multiple partitions
* Dedicated high-memory node

---

## 3️⃣ Database Scaling

Phase 1:

* Single Postgres

Phase 2:

* Read replicas

Phase 3:

* Shard by user_id
* Move heavy historical data to OLAP store

---

## 4️⃣ WebSocket Scaling

Market data is heavy.

Solution:

* Dedicated WebSocket cluster
* Use Redis Pub/Sub
* Or Kafka streaming

---

# 💰 Cost Optimization

Early Stage:

* Single region
* Multi-AZ
* Managed RDS
* Managed Kafka

Growth Stage:

* Reserved instances
* Move Kafka to self-managed
* Spot instances for stateless services

---

# 🌍 Multi-Region Strategy (Advanced)

Active-Passive:

* Primary region
* Secondary warm standby

Active-Active (Very Advanced):

* Hard for trading
* Matching engine usually single region
* Market data replicated globally


---

# 🏁 Final Summary

Core layers:

| Layer   | Purpose                |
| ------- | ---------------------- |
| Edge    | CDN + WAF              |
| Gateway | API control            |
| Core    | Order + Matching       |
| Async   | Kafka                  |
| State   | Wallet + DB            |
| Stream  | Market data            |
| HA      | Multi-AZ + replication |

