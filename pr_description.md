# PR Title: Swiggy is Down - Scale Simulation, Architecture Redesign, AWS Costs, Incident Runbook

## Cascade timeline

| Time | Event |
|---|---|
| T+0s | Push notification sent to 180M users |
| T+3s | PostgreSQL connection pool climbs toward 100/100 |
| T+5s | Pool exhaustion begins at about 394 RPS |
| T+8s | Node.js event loop backlog pushes latency up |
| T+10s | Payment gateway calls start timing out |
| T+12s | Promo race oversells discount budget |
| T+15s | Static assets saturate the NIC |
| T+18s | Node.js process runs into memory pressure |
| T+20s | All traffic is effectively failing |
| T+45m | On-call identifies the root cause |
| T+2h | Service restored after restart and connection flush |

## Peak RPS calculation

Peak RPS = (active users × calls per user) / seconds

- Active users: 10,000,000
- Calls per user: 3
- Time window: 60 seconds

Peak RPS = (10,000,000 × 3) / 60 = 500,000 RPS

## Architecture justification

| Component | Failure It Prevents | How It Prevents It |
|---|---|---|
| CloudFront CDN | Failure 5: NIC saturation | Serves images, JS, and CSS from the edge so Node never carries static traffic |
| Application Load Balancer | Failure 2: compute saturation | Spreads traffic across healthy instances and drops dead ones quickly |
| Redis cache | Failure 1: DB pool exhaustion | Keeps hot menu reads out of PostgreSQL with 5-minute TTL caching |
| Redis SETNX lock | Failure 4: promo race condition | Makes promo budget deduction atomic |
| PgBouncer | Failure 1: DB pool exhaustion | Reuses a small set of physical DB connections safely |
| RDS read replicas | Read/write contention | Sends read-heavy browsing traffic away from the primary |
| SQS payment queue | Failure 3: payment amplification | Moves slow payment work out of the request path |

## Cost summary

- Baseline monthly total: $1,048.44/month
- Peak event extra cost for 4 hours: $455.00

## Triage summary from the runbook

Check `RDS -> DatabaseConnections` first. If it is above 80%, treat it as DB pool exhaustion and follow the DB response steps. If the database looks healthy, check `ALB -> TargetResponseTime` and `EC2 -> CPUUtilization`; if P99 is above 2 seconds and CPU is high, it is compute saturation and you should scale the app fleet. If cache miss rate is above 50%, the problem is cache invalidation, and if SQS depth keeps rising, the payment workers are backed up. The first dashboard that turns red tells you the root cause within 30 seconds.
