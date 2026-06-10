# Failure Cascade Analysis - SwiftEats at World Cup Scale

## Executive Summary
**The Scenario:** India vs Pakistan World Cup Final, 8 PM IST. SwiftEats sends a 50% off promo to 180 million users. 10 million click simultaneously. Single Node.js server. Single PostgreSQL database (max_connections = 100). **Result:** Total system collapse in 18 seconds. ₹189 crore lost in 45 minutes to total recovery.

---

## Section 1: Traffic Simulation Math

### The Arrival Calculation

```
Total notification recipients:        180,000,000
Click-through rate on major promos:   8% (historically validated)
Users opening the app:                14,400,000
                                      ↓
Concentrated spike window:            60 seconds
  (The first 60s is when 99% of traffic arrives)

API calls per user in first 60s:
  - GET /restaurants (menu browse)     → 1 call
  - GET /restaurant/:id (details)      → 1 call  
  - POST /orders (place order)         → 1 call
  - Total:                             3 calls per user

Traffic calculation:
  Peak RPS = (10,000,000 users × 3 calls) / 60 seconds
  Peak RPS = 30,000,000 / 60
  Peak RPS = 500,000 requests per second
```

### Context - What Systems Handle What RPS

| System | Capacity | Our Scenario Ratio |
|--------|----------|-------------------|
| SwiftEats monolith (single Node.js) | ~12,000 RPS | 1× (baseline) |
| **Our peak demand** | **500,000 RPS** | **41.7× capacity** |
| Twitter (peak hour) | ~300,000 RPS | 0.6× our demand |
| Netflix (global) | ~800,000 RPS | 1.6× our demand |
| Google Search | ~8,500,000 RPS | 17× our demand |

**The physics:** We are asking a system built to handle 12,000 RPS to accept 500,000 RPS. This is not a scale problem. This is a collapse.

---

## Section 2: Component Capacity Numbers - The Hard Limits

### PostgreSQL Connection Pool

**Configured limit:** `max_connections = 100`

This is the hardest limit in the entire system. Every connection that is held blocks the others.

```
Query hold time analysis:
  - Simple menu query (GET /restaurants):    10–20ms
  - Restaurant detail query:                 15–30ms
  - Order write + validation:                50–100ms
  - Payment processing (synchronous):        200–2,000ms ← BLOCKER

At 500 RPS with 30% payment calls:
  - Non-payment RPS: 500 × 0.7 = 350 RPS
  - Payment RPS:     500 × 0.3 = 150 RPS

Connections held at any moment:
  = (non-payment RPS × avg query time) + (payment RPS × payment hold time)
  = (350 × 0.020s) + (150 × 0.800s)
  = 7 connections + 120 connections
  = 127 connections NEEDED
  
Pool available: 100 connections
Connection deficit: 127 - 100 = 27 connections queued

Pool exhaustion time:
  Connections saturate when: (hold_time × RPS_rate) = 100
  At 350 RPS non-payment: 350 × 0.020 = 7 connections held
  At just 100 RPS payment (slower ramp): 100 × 0.200ms hold time minimum = 20 more
  At 394 RPS total mixed load: Pool exhausts.
```

**Pool exhausts at approximately 394 RPS - within 5 seconds of spike start.**

### Node.js Event Loop Saturation

**Single process limits:**
- V8 heap: 4GB (default on t3.medium with 4GB RAM)
- Event loop callback queue: Limited by memory + CPU core
- Throughput: ~12,000–15,000 RPS before event loop backs up

```
At 500 RPS, if DB pool is exhausted:
  Each request waits in Node's event loop for a DB connection
  Node buffers these in memory: 500 requests × 50ms processing = queued requests
  At 15,000 pending requests: ~750MB memory (50KB per request)
  At 30,000 pending requests: OOM killed
  
Timeline: Saturation at T+5s, OOM at T+8s
```

### Synchronous Payment Calls - The Amplifier

**The killer:** Payment calls to Razorpay/PayU are synchronous. The database connection remains held during the entire 200–2000ms call.

```
Impact multiplier:
  Single query (10ms) = 1 connection × 10ms = 0.01 connection-seconds
  Payment call (800ms avg) = 1 connection × 800ms = 0.8 connection-seconds
  
  Amplification factor: 800/10 = 80× longer hold time
  
At 150 RPS of payments with 800ms hold time:
  Connections held by payments alone = 150 × 0.8s = 120 connections
  Pool size = 100 connections
  
INSTANT EXHAUSTION - even before non-payment queries build up.
```

### Node.js Heap Limit

**Memory per request:** ~50KB (headers + parsing + buffers)

```
4GB heap available
Available for request queuing: ~3.5GB (leaving 500MB for base runtime)

Max queued requests: 3,500MB / 50KB per request = 70,000 requests
At 500 RPS arriving: 70,000 / 500 = 140 seconds to OOM
But with exponential queueing (new requests arriving while old stall): OOM at ~30s
```

---

## Section 3: The Failure Cascade

### Failure 1: PostgreSQL Connection Pool Exhaustion
**Severity:** CRITICAL  
**Triggers at:** ~394 RPS (within 5 seconds of spike)  
**The failure:**
- All 100 connection slots occupied by slow queries and payment calls
- New connection requests rejected with `FATAL: remaining connection slots reserved for non-replication superuser connections`
- Every request waiting for a DB connection gets a hard error

**What users see:**
```
POST /orders → 500 Internal Server Error
GET /restaurants → 500 Internal Server Error
Error: unable to acquire database connection
```

**What breaks next:** Node.js event loop starts backing up as requests are rejected. CPU usage remains moderate but error rate spikes to 100%.

---

### Failure 2: Node.js Event Loop Saturation
**Severity:** CRITICAL  
**Triggers at:** ~12,000 RPS (concurrent with Failure 1, within 8 seconds)  
**The failure:**
- Requests queue faster than they can be processed
- Event loop callback queue grows: 100ms wait → 500ms wait → 5000ms wait
- New requests added to queue while old ones still waiting for connections
- Response times climb from 50ms to 30,000ms

**What users see:**
```
Requests timeout (30s) before receiving responses
App shows "Loading..." spinner forever
Rapid retries by users exacerbate the queue
```

**What breaks next:** As the queue grows, memory usage climbs. Node.js RSS (resident set size) climbs toward the 4GB heap limit.

---

### Failure 3: Synchronous Payment Call Amplification
**Severity:** CRITICAL (multiplier effect)  
**Triggers at:** Concurrent with Failure 1, at ~150 RPS of payment calls  
**The failure:**
- 30% of incoming requests are POST /orders with payment calls
- Each payment call holds a DB connection for 200–2000ms (average 800ms)
- 150 payment RPS × 0.8s hold time = 120 connections held
- Pool has 100 connections total
- Pool exhausts purely from payment calls, before any menu query completes

**What users see:**
```
Orders fail to process
"Payment gateway unavailable" even though gateway is healthy
UI shows spinning wheel then times out
```

**What breaks next:** Orders that fail still send notifications. Users retry. Traffic amplifies. The cascade accelerates.

---

### Failure 4: Promo Code Race Condition
**Severity:** HIGH (business impact, not availability)  
**Triggers at:** ~10 seconds, concurrent with other failures  
**The failure:**

```sql
-- Current implementation (VULNERABLE)
-- Thread 1
SELECT promo_budget_remaining FROM promos WHERE code='WORLDCUP50'
-- Result: 1,000,000 uses remaining

-- Thread 2 (concurrent, same query)
SELECT promo_budget_remaining FROM promos WHERE code='WORLDCUP50'
-- Result: 1,000,000 uses remaining (hasn't seen Thread 1's update yet)

-- Thread 1
UPDATE promos SET promo_budget_remaining = 999,999 WHERE code='WORLDCUP50'

-- Thread 2  
UPDATE promos SET promo_budget_remaining = 999,999 WHERE code='WORLDCUP50'
-- Race condition: Budget decremented twice, but by only 2 instead of 2
```

At 10,000 concurrent users hitting this race condition:
  - 10,000 threads read "budget remaining: 500,000"
  - 9,000 of them see "valid" before any UPDATE commits
  - All 9,000 confirm the discount to the user
  - Budget is actually exhausted after ~1,000 users
  - Users 1,001–9,000 received promo confirmation but backend never charged the discount

**What users see:**
```
"Promo applied! You saved ₹500"
Order placed at discounted price
But the discount budget was depleted 8,000 users ago → revenue loss/oversold discount
```

**What breaks next:** Finance team discovers budget overage. Negative margin on 8,000+ orders. Customer churn from delivery partners upset about lower margins.

---

### Failure 5: Static Asset NIC Saturation
**Severity:** HIGH (amplifies all other failures)  
**Triggers at:** ~15 seconds  
**The failure:**
- 10 million users opening the app simultaneously
- Each user loads the restaurant menu with images
- ~20 images × 200KB average per restaurant detail view = 4MB per user
- 10M users × 4MB = 40TB total image transfer

```
Bandwidth calculation:
  40TB / 60 seconds = ~667GB/s required
  
Typical cloud instance NIC:
  AWS t3.medium instance: ~5Gbps theoretical max
  = 625MB/s sustained
  
Image load required: 667GB/s
Instance capacity: 625MB/s
Deficit: 667GB/s - 0.625GB/s = 666.4GB/s OVER capacity

Network interface saturated in < 1 second of heavy image load
```

**What users see:**
```
App hangs trying to load restaurant images
Images load at 56k modem speeds (literally)
API requests compete with image transfer for the same NIC
All traffic effectively blocked
```

**What breaks next:** As NIC saturates, Node.js process cannot send any responses. Every connection waits for bandwidth. Effective response time becomes infinite. Users see timeouts on all requests.

---

### Failure 6: Monitoring Blindness
**Severity:** CRITICAL (recovery blocker)  
**Triggers at:** T+3s (concurrently with failures, but not detected until T+20m)  
**The failure:**
- No distributed tracing: Engineer cannot see which service is slow
- No correlation IDs: Cannot match a request across services
- Logs are not structured: Logs are human-readable but unsearchable
- No real-time dashboard: Must log in, navigate to CloudWatch, wait for data

```
On-call engineer at T+20m sees:
  Dashboard alert: "5xx error rate: 98%"
  Question: What's causing it?
  
Possible root causes (ordered by investigation time):
  1. Database connection pool exhaustion     ← Correct answer
  2. Payment gateway timeout
  3. Redis eviction
  4. CPU saturation
  5. Memory exhaustion
  6. Network saturation
  
Without structured logs + correlation IDs:
  Investigation time: 20–45 minutes
  
Meanwhile: System cascading, every minute = ₹4.2 crore lost
```

**What breaks next:** MTTD (Mean Time To Detect) is 45+ minutes instead of 2–3 minutes. By the time root cause is identified, the pile-up has caused cascading failures across other components.

---

## Section 4: The Timeline - Incident Progression

| Time | Event | System State | User Impact |
|------|-------|--------------|------------|
| T+0s | Push notification sent to 180M users | Healthy, baseline RPS ~500 | Users receive promo alert |
| T+1s | 5M users click notification, app opens | RPS climbing: 5K → 50K → 100K | Most users see home screen normally |
| T+3s | 10M users now active, hit /restaurants API | **PostgreSQL connections: 85/100** | First failures starting - some users get errors |
| T+4s | Payment calls accumulate in DB queue | **PostgreSQL connections: 100/100 (EXHAUSTED)** | 20% of requests failing with connection timeout |
| T+5s | Node.js event loop backing up, requests queuing | Response times: 50ms → 500ms | 50% of requests returning errors, 50% timing out |
| T+6s | DB connection queue overflow, cascading failures | New DB connections: **REJECTED** | 95% error rate - app unusable |
| T+8s | Event loop queue size: 15K requests, 750MB memory used | CPU: 95%, Memory: 80% | Users experiencing 30-60s wait times before timeout |
| T+10s | Promo race condition hits, budget oversold | 8K+ users got promo confirmation, budget exhausted | Inconsistent state: users think they saved money, backend says budget empty |
| T+12s | Payment gateway sees timeout spike | Payment calls in flight: 5K+ stuck | Payment failures starting - orders can't complete |
| T+15s | NIC saturation - restaurant images can't transfer | Bandwidth exhausted, 667GB/s requested vs 625MB/s available | App completely non-responsive - no images, no API responses |
| T+18s | Node.js process OOM - memory hits 4GB limit | Process receives SIGKILL | **Complete outage - all requests fail** |
| T+20s | Load balancer marks instance unhealthy (no response to health check) | Single instance: DEAD | Load balancer has no healthy targets to route to |
| T+45s | Manual alert reaches on-call engineer | Incident response initiated | 45 seconds of complete outage, ~₹31.5 crore lost |
| T+2m | On-call tries to restart process | Process starts, immediately receives spike again | Process crashes again within seconds |
| T+5m | Engineer realizes issue is not process crash - it's scale | Attempts to understand root cause | ₹21 crore lost so far |
| T+15m | Engineering team assembles, starts triaging | Multiple theories: DB, cache, payment gateway, network | ₹63 crore lost |
| T+25m | PgBouncer logs show connection exhaustion | Root cause identified: **DB pool** | Team replicates issue in staging |
| T+30m | Database connections flushed, replica failover performed | System slowly recovering | Orders from T+0m to T+30m still incomplete |
| T+45m | System fully restored, all instances healthy | Traffic normalized | **Total downtime: 45 minutes** |
| T+60m | Users finally receive orders or cancellations | Order fulfillment restarted | ₹189 crore in lost/cancelled orders |
| T+24h | Post-mortem meeting | Root cause: Synchronous payments + single Node.js + single DB | 8 action items assigned |

---

## Section 5: The Math - Why Failure 1 Dominates

**Question:** Given 500 RPS incoming, PostgreSQL pool = 100 connections, average query time = 20ms, average payment hold time = 800ms, 30% of requests make payment calls - how long until pool exhaustion?

**Answer:**

```
Breakdown of the 500 RPS:
  - 350 RPS non-payment (menu, detail, order validation)
  - 150 RPS payment (POST /orders with Razorpay call)

Connections held by non-payment queries:
  = RPS × avg_query_time
  = 350 × 0.020s
  = 7 connections held

Connections held by payment calls:
  = RPS × hold_time
  = 150 × 0.800s
  = 120 connections held

Total connections needed:
  = 7 + 120 = 127 connections

Pool available: 100 connections
Status: EXHAUSTED (need 27 more than available)

Queuing delay:
  Queue length per second: (127 - 100) × 500 RPS = 13,500 queued requests per second
  At this rate, queue fills to 100K+ requests in < 10 seconds
```

**The killer insight:** Even if payments were instant (0ms hold time), the pool would hold:
- 350 RPS × 20ms + 150 RPS × 10ms = 8.5 connections

But because payments are synchronous (800ms hold time), the pool needs 127 connections for just 500 RPS. We only have 100.

**This is the first domino. Everything else follows from this single calculation.**

---

## Conclusion

The cascade is not random. It follows physics and hard limits:

1. **Synchronous payments hold DB connections 80× longer** → Pool exhausts at 394 RPS
2. **Single instance can't buffer the backlog** → Node event loop saturates
3. **Single IP, no CDN → images kill the NIC** → All traffic effectively blocked  
4. **No atomicity on promo budget** → Users get charged wrong amounts
5. **No structured logging** → Root cause takes 45 minutes to find

Each failure is triggered by a specific capacity number. The system doesn't slowly degrade. **It collapses.**

The solution is not incremental. It requires changing every single layer: compute (load balancer + multiple instances), database (PgBouncer + replicas), cache (Redis), and architecture (async payments + CDN).

Every choice in the redesigned architecture directly prevents one of these failures.
