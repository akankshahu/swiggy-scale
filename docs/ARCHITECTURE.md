# Architecture Redesign - Multi-Tier System for 10M Users

## Section 1: The Current Monolith (What We're Killing)

```
                    180M Users Push Notification
                              ↓
                    10M Users Click (8 PM IST)
                              ↓
                    500,000 RPS Incoming
                              ↓
        ┌─────────────────────────────────────────┐
        │   Single Node.js Express Server         │
        │   • 1 process, 1 CPU, 4GB RAM           │
        │   • MAX THROUGHPUT: ~12,000 RPS         │  ⚠️ Failure 2
        │   • /restaurants (menu api)             │     Event Loop
        │   • /restaurant/:id (details)           │     Saturation
        │   • POST /orders (order placement)      │
        │   • Payment processing (SYNCHRONOUS)    │  ⚠️ Failure 3
        │   • Delivery tracking                   │     Payment
        │   • Promo code validation               │     Amplification
        │   • Image serving (direct from Node)    │  ⚠️ Failure 5
        │                                         │     NIC Saturation
        └─────────────────────────────────────────┘
                          │
                          ↓
        ┌─────────────────────────────────────────┐
        │   Single PostgreSQL Instance            │
        │   • max_connections = 100               │  ⚠️ Failure 1
        │   • No connection pooler                │     Pool Exhaustion
        │   • Single node (no replicas)           │     at 394 RPS
        │   • No indexes on orders.user_id        │
        │   • Reads and writes compete            │
        │   • Synchronous payment calls hold      │
        │     connections for 200-2000ms          │
        └─────────────────────────────────────────┘
                          ↓
        ┌─────────────────────────────────────────┐
        │   No Cache Layer                        │  ⚠️ Failure 4
        │   Every menu read hits the DB           │     Race Condition
        │   Promo budget: SELECT then UPDATE      │     on Promo Budget
        │   (not atomic - TOCTOU race)            │
        └─────────────────────────────────────────┘

CRITICAL FAILURES ANALYZED IN CASCADE:
  Failure 1: DB pool exhausts at 394 RPS (within 5s)
  Failure 2: Event loop backs up, response times 50ms → 30s
  Failure 3: Synchronous payments = 80× connection hold time
  Failure 4: Promo budget not atomic = oversold discounts
  Failure 5: Images kill NIC: 667GB/s demanded vs 625MB/s capacity
  Failure 6: No structured logging = 45min MTTD
```

---

## Section 2: Redesigned Multi-Tier Architecture

```
                    180M Users Notification
                              ↓
            ┌───────────────────────────────┐
            │   CloudFront CDN               │  ← KILLS FAILURE 5
            │   • Restaurant images (200KB)  │    Images served from 450+ edge
            │   • Static menus (JSON)        │    locations globally
            │   • JS/CSS/fonts               │    40TB/min → 0 bytes to origin
            │   • TTL: Images 24h, menus 5m  │
            │   • Max throughput: unlimited  │
            └───────────────────────────────┘
                         │ (API traffic only)
                         ↓
            ┌───────────────────────────────┐
            │  Application Load Balancer     │  ← MULTI-INSTANCE
            │  (AWS ALB)                    │    LOAD DISTRIBUTION
            │  • SSL termination            │
            │  • Health checks (5s interval)│
            │  • Rate limiting: 100 req/IP  │
            │  • Auto-scale trigger: 70% CPU│
            │  • Sticky sessions for state  │
            └───────────────────────────────┘
             ↙      ↓      ↙      ↓      ↙
        [N1]      [N2]      [N3]      [N4]
    ┌─────────┐┌─────────┐┌─────────┐┌─────────┐
    │ Node.js │││ Node.js │││ Node.js │││ Node.js │
    │Instance │││Instance │││Instance │││Instance │
    │         │││         │││         │││         │
    │ 12K RPS │││ 12K RPS │││ 12K RPS │││ 12K RPS │
    │Each     │││Each     │││Each     │││Each     │
    │4-20 per ││ 4-20 per │ │ 4-20 per │ │ 4-20 per │
    │event    │││event    │││event    │││event    │
    └─────────┘└─────────┘└─────────┘└─────────┘
         │          │          │          │
         │          └──────┬───┘          │
         └─────────────────┼─────────────┘
                           ↓
            ┌───────────────────────────────┐
            │  Redis Cluster (ElastiCache)  │  ← KILLS FAILURE 1
            │  • Menus cached (TTL 5m)      │    80% of DB reads
            │  • Restaurant details (TTL 1h)│    never hit DB
            │  • Promo budget atomic lock   │
            │  • Cache hit rate: 85%+       │  ← KILLS FAILURE 4
            │  • SETNX for promo atomicity  │    Budget is atomic
            │  • Max ops/sec: 100K+ per node│
            │  • 3-node cluster for HA      │
            └───────────────────────────────┘
                           ↓
            ┌───────────────────────────────┐
            │  PgBouncer Connection Pool    │  ← KILLS FAILURE 1
            │  (Connection Pooler)          │    DB pool limit
            │  • Physical connections: 100  │    upgraded via pooling
            │  • Application pool: 5,000+   │
            │  • Connection reuse ratio 50:1│
            │  • Mode: transaction          │
            └───────────────────────────────┘
                           ↓
        ┌──────────────────────────────────────────────┐
        │  PostgreSQL Primary (Writes Only)            │
        │  • max_connections = 100 (via PgBouncer)    │
        │  • Indexes on: orders.user_id, promos.code  │
        │  • Write throughput: ~5,000 ops/sec         │
        │  • Replication lag: <1s                      │
        └──────────────────────────────────────────────┘
           │                    │
           ├────────────────────┼──────────────────┐
           ↓                    ↓                  ↓
     ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
     │Read Replica 1│   │Read Replica 2│   │Read Replica 3│
     │(Restaurants) │   │(Orders)      │   │(Analytics)   │
     │~3,000 ops/s  │   │~3,000 ops/s  │   │~1,000 ops/s  │
     └──────────────┘   └──────────────┘   └──────────────┘
        Handles all      Handles all        Non-critical
        restaurant       order history      reports only
        browsing         & user data
        reads

            ┌───────────────────────────────┐
            │  SQS Payment Queue             │  ← KILLS FAILURE 3
            │  (Async Payment Processing)    │    Payments async
            │  • Message retention: 3 days   │    don't hold
            │  • DLQ for failures            │    connections
            │  • Throughput: 100K msgs/sec   │
            │  • Workers subscribe to queue  │
            └───────────────────────────────┘
                           ↓
            ┌───────────────────────────────┐
            │  Payment Worker Service       │
            │  • Async order processing     │
            │  • 3-5 worker instances       │
            │  • Retries with exponential   │
            │    backoff                    │
            │  • Webhook confirms to user   │
            └───────────────────────────────┘
```

---

## Section 3: Component Justification Table

This table maps every new component to the specific failure it prevents:

| Component | Layer | Failure It Prevents | How It Prevents It | Capacity Gain |
|-----------|-------|-------------------|-------------------|---------------|
| **CloudFront CDN** | Edge/Static | Failure 5: NIC Saturation | Serves 40TB/min of images from 450+ edge locations instead of from origin Node.js. Reduces origin traffic to near-zero for static assets. | ~500,000 RPS asset throughput offloaded |
| **ALB** | Ingress | Single Point of Failure | Distributes 500K RPS across 4–20 Node.js instances. Health checks detect instance failures in 5s. Auto-scaling adds instances when CPU hits 70%. | From 1 instance (12K RPS) to 20 instances (240K+ RPS) |
| **Multiple Node.js Instances** | Compute | Failure 2: Event Loop Saturation | Each instance handles 12K RPS independently. 4 instances = 48K RPS, 20 instances = 240K RPS. No single instance is saturated. | 20× throughput (from 12K to 240K RPS per tier) |
| **Redis Cache** | Cache Layer | Failure 1: DB Pool Exhaustion (80% of reads) | 85%+ of menu read requests return from Redis in <1ms instead of hitting PostgreSQL. Reduces DB load from 500K RPS to ~75K RPS. | Effective DB capacity: 12,000 RPS → 40,000+ RPS |
| **Redis SETNX** | Cache Layer | Failure 4: Promo Race Condition | Promo budget check and decrement is atomic (single Redis operation). No SELECT-then-UPDATE race. First request wins, subsequent requests fail atomically. | 0 oversold discounts (vs thousands in monolith) |
| **PgBouncer** | DB Pooler | Failure 1: DB Pool Exhaustion (remaining 20%) | Maintains 100 physical DB connections but accepts 5,000+ application-level connections. Connection reuse ratio 50:1. Queries reuse connections after commit. | Effective connections: 100 → 5,000 |
| **Read Replicas (×3)** | Database | Write/Read Contention | Restaurant browsing (read-heavy) goes to Replica 1. Order history (read-heavy) goes to Replica 2. Only writes hit primary. No lock contention. | Read throughput: 5K/sec → 12K/sec per replica |
| **SQS Payment Queue** | Message Queue | Failure 3: Synchronous Payment Amplification | Order write completes (10ms), message published to SQS (1ms), connection released. Payment call handled async by workers. Connection hold time: 800ms → 11ms | Connection hold reduction: 72× shorter |
| **Structured Logging + Correlation IDs** | Observability | Failure 6: Monitoring Blindness | Every request tagged with correlation ID. Logs structured as JSON with fields: timestamp, service, latency, error_code. Root cause identifiable in 2–3 minutes instead of 45. | MTTD: 45min → 3min |

---

## Section 4: How Each Component Prevents Cascade Failures

### Preventing Failure 1: DB Pool Exhaustion

**Without fix:** 500K RPS × 30% payment calls × 0.8s hold time = 120 connections held by payments alone = pool exhausted

**With PgBouncer + Redis + Async Payments:**
```
Query breakdown after fixes:
  - 500K RPS incoming
  - 85% (425K) never hit DB (Redis cache hit)
  - 15% (75K) hit DB
    - 70% (52.5K) read-only (go to replicas, no connection hold)
    - 30% (22.5K) write+read (go to primary)

Connections needed on primary:
  = (22.5K × 0.020s hold time) + (5K payment msgs/s × 0.011s hold)
  = 450 + 55
  = 505 connections needed
  
Available via PgBouncer: 5,000 application connections
Actual DB connections: 100 (pooled and reused)

Result: Pool never exhausts. System handles 500K RPS.
```

### Preventing Failure 2: Event Loop Saturation

**Without fix:** Single Node.js instance gets 500K RPS, queue backs up to 70K requests, OOM crash

**With ALB + Auto-scaling:**
```
After redesign:
  - ALB distributes 500K RPS across instances
  - Each instance: 500K / 20 instances = 25K RPS per instance
  - Each instance capacity: 12K RPS sustained
  - CPU per instance: ~70% (within healthy range)
  - No queue backup
  - Response time: 50ms consistently
  
If CPU exceeds 70%, auto-scaling adds 2 more instances:
  - 22 instances × 25K RPS per instance = 550K RPS capacity
  - CPU drops to 55%
  - Cost: +$0.33/hr for 4 hours = $1.32 extra
```

### Preventing Failure 3: Payment Amplification

**Without fix:** 150 RPS × 0.8s hold = 120 connections held by payment calls alone

**With SQS + Async Workers:**
```
New payment flow:
  1. User places order → Node.js writes to DB (20ms) + publishes to SQS (1ms) = 21ms
     Connection released after 21ms
  
  2. Payment worker pulls message from SQS (async, background)
  3. Worker calls Razorpay API (800ms) - NOT holding any app-layer connection
  4. Worker writes payment status to DB
  5. Webhook confirms to user

Connection hold time:
  Before: 800ms (payment call held connection)
  After: 21ms (DB write + SQS publish only)
  Reduction: 38× shorter hold time

Connections saved:
  Before: 150 RPS × 0.8s = 120 connections
  After: 150 RPS × 0.021s = 3 connections
  Savings: 117 connections freed
```

### Preventing Failure 4: Promo Race Condition

**Without fix:** 10,000 concurrent users read "budget: 1,000,000", all see valid, all confirm discount

**With Redis SETNX (Atomic Decrement):**
```
New promo flow (atomic operation):
  User clicks "apply promo"
  
  Redis command: SETNX "promo:WORLDCUP50:applied:user123" "true"
  AND
  Redis command: DECR "promo:WORLDCUP50:budget"
  
  These two operations are ATOMIC at Redis level.
  
  Result:
    - First 1,000,000 users: DECR succeeds, counter goes 999,999 → 0
    - User 1,000,001: DECR returns -1, validation fails, promo rejected
    - No race condition possible - the counter is the source of truth
    - Budget is exact: no oversold discounts
    
  Consistency: 100% (vs thousands of oversold discounts in monolith)
```

### Preventing Failure 5: NIC Saturation

**Without fix:** 40TB/min of images from Node.js = 667GB/s required vs 625MB/s available

**With CloudFront CDN:**
```
Before:
  10M users × 20 images × 200KB = 40TB transfer
  All from single Node.js NIC
  Bandwidth: 40TB/60s = 667GB/s
  Instance NIC: 625MB/s
  Status: SATURATED

After:
  10M users request images → CloudFront edge (geographically closest)
  CloudFront pulls from S3 origin (if cache miss): <1TB total (1% hit rate assumed)
  1TB/60s = 16.6GB/s from origin (acceptable)
  
  Benefit:
    - ~99% of image requests never reach origin
    - 40TB of user traffic → 0TB to origin
    - Node.js NIC completely free for API traffic
    - Users see <100ms image load time (edge locations)
```

---

## Section 5: Deployment Architecture

### Traffic Flow During Peak Event

```
User Request → CloudFront (static assets)
              OR
              → ALB (dynamic APIs)
                  ↓
              → [N1-N20 instances]
                  ↓
              → Redis Cache (85% hit rate) → Return immediately
              OR
              → PgBouncer → PostgreSQL
                  ↓
              → Replicas (read-only)
              
Async Path:
  Order write → SQS → Payment Workers (background)
```

### Scaling Configuration

**Baseline (normal traffic):**
- 4 Node.js instances (ALB distributes ~125K RPS per instance)
- 1 PostgreSQL primary (via PgBouncer)
- 2 Read Replicas
- 3 Redis nodes (cluster mode)

**Peak Event (World Cup night):**
- Auto-scale to 20 Node.js instances (25K RPS per instance)
- PostgreSQL upgrades to larger instance (temporary)
- Redis cluster expanded to 6 nodes
- SQS payment workers scaled to 10 instances

**Rollback:**
- ALB continues routing to healthy instances
- Automatic rollback triggered if error rate > 20% for 5min
- Database schema changes never rolled back (only app code)

---

## Conclusion

The redesigned architecture prevents all 6 cascading failures through these principles:

1. **Horizontal Scaling** - No single component is a bottleneck
2. **Caching** - 85% of queries never hit the database
3. **Asynchronous Processing** - Long operations don't hold resources
4. **Connection Pooling** - Limited resources (DB connections) are shared efficiently
5. **Read Replicas** - Reads and writes don't compete
6. **Observability** - Root cause identifiable in minutes, not hours
7. **Atomic Operations** - No race conditions on critical business logic

**Capacity Improvement:**
- From: 12,000 RPS (single instance, single DB)
- To: 500,000+ RPS (horizontal scaling to 20 instances, read replicas, cache)
- Improvement: 41.7× capacity increase with proportional cost increase

Every component is justified. Nothing is added for "best practice" without preventing a specific failure.
