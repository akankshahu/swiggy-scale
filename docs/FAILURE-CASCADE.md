# Failure Cascade Analysis - SwiftEats at World Cup Scale

## Executive Summary
India vs Pakistan World Cup Final. A 50% promo is sent to 180 million users. About 10 million users click within 60 seconds. The system starts as a single Node.js process and a single PostgreSQL database with `max_connections = 100`. The result is a deterministic cascade: DB pool exhaustion first, event-loop saturation next, and total service failure within seconds.

## Section 1: Traffic Simulation Math

### Arrival Math

```text
Total push recipients:            180,000,000
Estimated click-through rate:     8%
Users opening the app:            14,400,000
Concentrated spike window:        60 seconds
Assumed active users in burst:    10,000,000

API calls per user in first minute:
  - GET /restaurants
  - GET /restaurant/:id
  - POST /orders
Total: 3 calls per user

Peak RPS = (active users × calls per user) / seconds
Peak RPS = (10,000,000 × 3) / 60
Peak RPS = 500,000 requests/sec
```

### RPS Context

| System | Capacity |
|---|---:|
| SwiftEats monolith | ~12,000 RPS |
| Our scenario | 500,000 RPS |
| Ratio | 41.7× capacity |

### Why the DB Pool Exits First

```text
Given:
  PostgreSQL max_connections = 100
  Average query time = 20ms = 0.02s
  Average payment hold time = 800ms = 0.8s
  Payment share = 30%

Connections held at any moment =
  (non-payment RPS × query_time) + (payment RPS × payment_hold_time)

Let total RPS = r
Non-payment RPS = 0.7r
Payment RPS = 0.3r

Connections held = (0.7r × 0.02) + (0.3r × 0.8)
Connections held = 0.014r + 0.24r
Connections held = 0.254r

Set connections held = 100:
100 = 0.254r
r = 393.7 RPS

Pool exhaustion trigger ≈ 394 RPS
```

### Capacity Numbers

- PostgreSQL configured limit: `max_connections = 100`
- Node.js event loop saturation: about 12,000–15,000 RPS on one t3.medium
- Payment call latency: 200–2,000ms, average 800ms, and it holds the DB connection for the whole call
- Heap pressure: the 4GB node process OOMs once queued requests grow into the tens of thousands
- Static asset transfer: 10M users × 20 images × 200KB = 40TB of origin traffic in the first minute

## Section 2: The Cascade

### Failure 1: PostgreSQL Connection Pool Exhaustion
**Severity:** CRITICAL
**Trigger:** ~394 RPS
**User-visible behavior:** requests time out or return `500` while waiting for a DB connection
**Next break:** Node starts queueing requests and the event loop latency rises sharply

### Failure 2: Node.js Event Loop Saturation
**Severity:** CRITICAL
**Trigger:** ~12,000 RPS sustained, or much sooner once requests are stuck waiting on DB
**User-visible behavior:** spinner hangs, retries increase, latency climbs from 50ms to seconds
**Next break:** memory growth pushes the process toward OOM

### Failure 3: Synchronous Payment Amplification
**Severity:** CRITICAL
**Trigger:** Concurrent with Failure 1, because 30% of traffic holds a DB connection for 800ms
**User-visible behavior:** order placement stalls after payment start and eventually fails
**Next break:** every failed attempt triggers retry storms and more connection pressure

### Failure 4: Promo Code Race Condition
**Severity:** HIGH
**Trigger:** Within 10 seconds, when many users validate promo state concurrently
**User-visible behavior:** users receive “promo applied” even after the budget is effectively exhausted
**Next break:** oversold discount budget and revenue leakage

### Failure 5: Static Asset NIC Saturation
**Severity:** HIGH
**Trigger:** Within 15 seconds of the app open spike
**User-visible behavior:** images and static assets fail to load, making the app appear broken even before API failures
**Next break:** the single Node process spends its network budget serving media instead of APIs

### Failure 6: Monitoring Blindness
**Severity:** HIGH
**Trigger:** Immediate during the incident because there is no structured logging, correlation ID, or traces
**User-visible behavior:** on-call sees only “500s rising” without root cause
**Next break:** MTTD stretches to 20–45 minutes, making the outage cost worse

## Section 3: T+0s to T+2h Timeline

| Time | Event |
|---|---|
| T+0s | Push notification sent to 180M users |
| T+3s | DB connections spike toward 100/100 |
| T+5s | PostgreSQL pool exhausts at about 394 RPS |
| T+8s | Node event loop backlog grows and response times spike |
| T+10s | Payment calls time out while holding connections |
| T+12s | Promo budget race causes oversold discounts |
| T+15s | Static image traffic saturates the single server NIC |
| T+18s | Node process hits memory pressure and begins crashing |
| T+20s | Load balancer health checks would fail if one existed; all traffic errors |
| T+45m | On-call identifies the root cause from manual digging |
| T+2h | Service restored after restart, connection flush, and traffic reduction |

## Section 4: Cascade Reasoning Challenge

If 500 RPS enters the system with 30% payments and 800ms payment hold time, the pool needs 0.254 × 500 = 127 connections. With only 100 connections available, the DB pool is exhausted.

## Section 5: What the Math Means

The important lesson is not that one number is bad. It is that every limit is hard:

- One slow synchronous payment call can monopolize a database connection.
- One saturated connection pool pushes all other requests into a queue.
- One queue turns a normal Node process into a memory leak.
- One promo race converts a traffic spike into revenue loss.
- One missing CDN turns static files into an outage amplifier.

That is the failure cascade: each broken boundary pushes pressure into the next one until the system stops serving users entirely.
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
