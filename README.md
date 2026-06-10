<<<<<<< HEAD
# Swiggy Scale - "Swiggy is Down" Assignment

One-line: Failure-cascade analysis, architecture redesign, AWS cost estimate, and incident runbook for a Swiggy-like monolith under a World Cup promo spike.

## Scenario
India vs Pakistan World Cup Final. 180M push notifications sent, ~10M users open the app concentrated in 60s. Backend: single Node.js process + single PostgreSQL (max_connections=100). Can this survive? If not, what to build?

## Documents
- `docs/FAILURE-CASCADE.md` — Full traffic math, component capacity, failure triggers, and incident timeline
- `docs/ARCHITECTURE.md` — Redesigned multi-tier architecture (CDN, ALB, Redis, PgBouncer, Replicas, SQS)
- `docs/COST-ESTIMATE.md` — Real AWS instance types, hourly rates, baseline and peak cost calculations
- `docs/RUNBOOK.md` — 5-step on-call runbook with alarms, triage, response, rollback, and postmortem template

## Key Findings (top 4)
- PostgreSQL `max_connections = 100` exhausts at ~394 RPS with 30% payments holding 800ms each.
- A single Node.js instance (~12K RPS) cannot absorb a concentrated 500K RPS spike — the system collapses within 18s.
- Serving images from the app causes NIC saturation: 10M users × 20 images × 200KB ≈ 40TB in 60s.
- An integrated solution (CloudFront, Redis, PgBouncer, SQS, read replicas, ALB) handles 500K+ RPS for an incremental cost (~$70) during a 4-hour peak.

## Architecture Overview
Short: Offload static assets to CloudFront, cache reads in Redis, use PgBouncer + read replicas for DB, make payments asynchronous via SQS and workers, and autoscale stateless Node.js behind an ALB.

## Tech Stack Context
Node.js, PostgreSQL (RDS), Redis (ElastiCache), AWS (EC2, ALB, CloudFront, SQS), PgBouncer

## Next Steps (to finish submission)
1. Create a public GitHub repo named `swiggy-scale`, push this branch (`swiggy-scale`) and open a PR to `main`.  
2. Record a 3–5 minute video walkthrough (FAILURE-CASCADE.md + ARCHITECTURE.md) and upload to Google Drive.  
3. Submit PR link and video link to the assignment form.


=======
# swiggy-scale
>>>>>>> origin/main
