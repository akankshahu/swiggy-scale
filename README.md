# Swiggy is Down - Scale Simulation & Incident Architecture

This repository analyzes a Swiggy-like monolith under a World Cup promo spike and redesigns it into a system that can survive the load.

## Scenario
India vs Pakistan World Cup Final, 8 PM IST. A 50% promo goes out to 180 million users, about 10 million click within a minute, and the backend starts as a single Node.js server talking to a single PostgreSQL database with `max_connections = 100`.

## Documents
| File | What it contains |
|---|---|
| [docs/FAILURE-CASCADE.md](docs/FAILURE-CASCADE.md) | Traffic math, hard capacity limits, failure triggers, and the incident timeline |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Current monolith, redesigned multi-tier system, and component justification table |
| [docs/COST-ESTIMATE.md](docs/COST-ESTIMATE.md) | Baseline and peak AWS cost calculations with instance types and formulas |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | Alerting, triage, response, rollback, and postmortem runbook for on-call use |

## Key Findings
- PostgreSQL pool exhaustion lands first at about 394 RPS because synchronous payment calls hold connections for 800ms.
- The monolith’s single Node.js process tops out around 12,000 RPS, so the spike demand of 500,000 RPS is more than 40× capacity.
- Serving images from Node creates a NIC bottleneck long before the API logic finishes, so static assets must move to a CDN.
- Redis plus atomic promo locking removes the race condition that would oversell the discount budget in seconds.
- Async payments, read replicas, and PgBouncer turn the outage from a hard collapse into a manageable scaling event.

## Architecture Overview
The redesigned system pushes static content to CloudFront, routes API traffic through an ALB, caches hot reads in Redis, pools DB connections with PgBouncer, and moves payments into an async SQS workflow. That lets Node stay stateless while PostgreSQL handles only the work it is best at.

## Tech Stack Context
Node.js, PostgreSQL, Redis, AWS EC2, AWS ALB, CloudFront, SQS, ElastiCache, RDS, and PgBouncer.
