PR Title: Swiggy is Down - Scale Simulation, Architecture Redesign, AWS Costs, Incident Runbook

---

## Cascade timeline (T+0s → T+2h)

| Time | Event |
|------|-------|
| T+0s | Push notification sent to 180M users |
| T+3s | PostgreSQL connection pool exhausted (100/100) |
| T+5s | Node.js event loop backing up - response times 50ms → 500ms |
| T+8s | New DB connections rejected - all requests erroring |
| T+10s | Payment gateway calls timing out |
| T+12s | Promo race condition - budget depleted, oversold discounts |
| T+15s | Static assets saturate NIC - API unreachable |
| T+18s | Node.js OOM crash - process exits |
| T+20s | Load balancer marks all instances unhealthy |
| T+45m | On-call identifies root cause |
| T+2h | System restored after manual restart + DB connection flush |

---

## Peak RPS calculation

Peak RPS = (active users × calls per user) / 60s

Assumptions:
- Push recipients: 180,000,000
- Click-through rate: 8% → 14,400,000 users
- Concentrated window: 60s
- API calls per user: 3 (GET /restaurants, GET /restaurant/:id, POST /orders)

Peak RPS = (10,000,000 users × 3 calls) / 60 = 30,000,000 / 60 = 500,000 RPS

---

## Architecture component justification (excerpt)

| Component | Failure It Prevents | How It Prevents It |
|-----------|---------------------|---------------------|
| CloudFront CDN | Failure 5: NIC saturation | Serves static images from edge, reducing origin bytes to near-zero |
| ALB | Single point of failure + load distribution | Distributes 500K RPS across instances, health checks, rate limiting |
| Redis (ElastiCache) | Failure 1: DB pool exhaustion | Caches menus & promo state; 85% cache hit reduces DB load substantially |
| PgBouncer | Failure 1: DB pool exhaustion | Pools physical DB connections while accepting many app connections |
| SQS (Payment Queue) | Failure 3: synchronous payment amplification | Makes payments async so DB connections are not held during external calls |
| Read Replicas | Read/write contention | Offloads read-heavy traffic from primary DB |

---

## Cost summary (required numbers)

- Baseline monthly total: ≈ $1,050/month (EC2 ×4 t3.medium, RDS primary + 2 replicas db.r6g.large, ElastiCache ×3, ALB, CloudFront 10TB, SQS)
- Peak event extra cost (4 hours): ≈ $70 (autoscaling instances, temporary DB upgrade, CloudFront surge, extra SQS/worker costs)

---

## Triage paragraph (from runbook Step 2)

Open dashboards in this order: 1) CloudWatch → RDS → DatabaseConnections. If `>80%` → DB pool exhausted → follow DB response steps. 2) If DB looks healthy, check ALB P99 latency and EC2 CPU across instances. If P99 > 2s and CPU high → compute saturation → scale instances and enable feature flags. 3) If cache miss rate > 50% → cache invalidation; scale Redis or rollback recent deploy. 4) If SQS depth high → payment worker backlog; scale workers or pause order intake. The first dashboard that shows red identifies the likely root cause within 30s.

---

Files changed: `docs/FAILURE-CASCADE.md`, `docs/ARCHITECTURE.md`, `docs/COST-ESTIMATE.md`, `docs/RUNBOOK.md`, `README.md`
