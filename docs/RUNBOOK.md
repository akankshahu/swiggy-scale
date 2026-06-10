# Incident Runbook - SwiftEats

**Purpose:** Actionable 5-step runbook for a junior engineer to detect, triage, and respond to incidents during peak events.

---

## STEP 1 - DETECT: Required Alarms (CloudWatch)

- **ALB5xxHigh (Critical):** `ALB/HTTPCode_Target_5XX_Count` > 5% of requests for 2 minutes → Page on-call (Critical)
- **RDSConnectionsHigh (Warning):** `RDS/DatabaseConnections` > 80% of `max_connections` for 1 minute → Warning
- **NodeCPUHigh (Warning):** `EC2/CPUUtilization` > 80% on >50% instances for 3 minutes → Warning
- **RedisMemoryHigh (Warning):** `ElastiCache/BytesUsedForCache` > 75% of node memory → Warning
- **SQSQueueDepthHigh (Warning):** `ApproximateNumberOfMessagesVisible` > 10,000 → Warning
- **P99LatencyHigh (Critical):** `ALB/TargetResponseTime` P99 > 2s for 2 minutes → Page on-call (Critical)
- **PromoBudgetLow (Warning):** Custom metric `PromoBudget/RemainingPercent` < 10% → Pause distribution

Each alarm must: alert channel `#oncall-prod` (Slack), page primary on-call, and create a PagerDuty incident.

---

## STEP 2 - TRIAGE: 30s Decision Checklist

1. Open dashboards in this order (CloudWatch shortcuts):
   - `RDS -> DatabaseConnections`
     - If `>80%` → go to **3a: DB pool exhausted**
   - `ALB -> TargetResponseTime` (P99)
     - If `P99 > 2s` and `5xx` rising → go to **3b: Compute saturation**
   - `ElastiCache -> CacheMisses` (% Misses)
     - If `CacheMissRate > 50%` → go to **3c: Cache invalidation**
   - `SQS -> ApproximateNumberOfMessagesVisible`
     - If `>50,000` → go to **3d: Payment queue backlog**
   - If none show red, check `Network (CloudFront origin errors)` for origin egress spikes.

Write one-line summary into incident channel: cause hypothesis + top-3 visible symptoms.

---

## STEP 3 - RESPOND: Component-Specific Actions

### 3a: DB Connection Pool Exhausted (Primary symptom: `DatabaseConnections` near max)

What to check (30s):
- Run (from bastion or psql):
  ```bash
  psql "host=<DB_PRIMARY> user=<admin> dbname=<db>" -c "SELECT pid, usename, state, query, now()-query_start AS duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 20;"
  ```
- CloudWatch: `RDS -> DatabaseConnections`, `RDS -> FreeableMemory`, `EnhancedMonitoring` for `processlist`.

Immediate safe actions (do in order):
1. Identify top long-running queries and terminate only those clearly stuck (long payment waits):
   ```sql
   SELECT pid FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '10s';
   -- for each pid you will terminate:
   SELECT pg_terminate_backend(<pid>);
   ```
   - Success: `DatabaseConnections` drops by >10 within 30s.
2. If termination is insufficient and `pg_terminate_backend` fails, scale read replicas or increase PgBouncer pool size (if PgBouncer exists):
   ```bash
   # Example: increase RDS instance class (takes minutes)
   aws rds modify-db-instance --db-instance-identifier swifteats-primary --db-instance-class db.r6g.4xlarge --apply-immediately
   ```
   - Success: CPU or connection queue begins to fall; metric improvement may take 2-5 minutes.
3. If payments are holding connections, pause accepting new orders via feature flag or API gateway rule:
   - Set feature flag `accept-orders = false` in FeatureFlag service OR
   - ALB Rule: return `503` on `/orders` path temporarily.
   - Success: `DatabaseConnections` should drop as new payments stop.

Who: Database on-call (`#db-oncall`). Notify `#platform-oncall` and `#product-oncall`.

When resolved: `DatabaseConnections < 50%` and `ALB 5xx rate < 1%` for 5 minutes.

---

### 3b: Node.js Compute Saturation (High 5xx/latency; CPU high across instances)

What to check (30s):
- CloudWatch: `EC2 CPUUtilization`, `ALB HealthyHostCount`, `ALB RequestCount`.
- Instance logs: `journalctl` or container logs for OOM messages.

Immediate actions:
1. Increase instance count via Auto Scaling Group.
   ```bash
   aws autoscaling set-desired-capacity --auto-scaling-group-name swifteats-api-asg --desired-capacity 20
   ```
   - Success: new instances register healthy in ALB within ~60-120s; P99 latency reduces.
2. Temporarily block static asset routes to free CPU (if CDN misconfigured):
   - Adjust ALB listener rule to redirect `/assets/*` to `503` or CloudFront origin.
3. Enable circuit-breaker for non-critical endpoints (analytics, recommendations).

Who: App on-call (`#app-oncall`). Notify `#platform-oncall`.

When resolved: CPU across instances < 70% and P99 latency < 500ms for 5 minutes.

---

### 3c: Redis Cache Miss Rate Spike (Cache invalidation)

What to check (30s):
- ElastiCache: `CacheMissRate`, `EngineCPUUtilization`, `CurrConnections`.
- Recent deploys: Did a deploy clear cache keys?

Immediate actions:
1. If miss rate high due to mass TTL expiry, enable `stale-while-revalidate` fallback in app config to return cached JSON while repopulating.
2. Scale the cluster (add nodes):
   ```bash
   aws elasticache modify-replication-group --replication-group-id swifteats-redis --apply-immediately --cache-node-ids-to-add 3
   ```
3. If a bad deploy cleared keys, rollback the deploy (see STEP 4) and let cache warm.

Who: Cache on-call (`#platform-oncall`).

Success: `CacheHitRate > 80%` within 5-10 minutes.

---

### 3d: Payment Queue Backed Up (SQS depth high)

What to check (30s):
- SQS `ApproximateNumberOfMessagesVisible`, worker logs, CloudWatch for `ReceiveMessage` and `ApproximateAgeOfOldestMessage`.

Immediate actions:
1. Increase payment worker count (ECS service desired count):
   ```bash
   aws ecs update-service --cluster swifteats-workers --service payments --desired-count 10
   ```
2. If workers are failing, inspect DLQ for pattern; if external gateway down, set retries and move failing messages to DLQ after 3 attempts.
3. If backlog growing faster than workers can process, throttle `POST /orders` using ALB rate limiting or feature flag.

Who: Payments on-call (`#payments-oncall`).

Success: `ApproximateNumberOfMessagesVisible` trending downward and `ApproximateAgeOfOldestMessage < 120s`.

---

## STEP 4 - ROLLBACK (Application Code Only)

When to rollback:
- Error rate `5xx > 20%` for >5 minutes and no active external dependency causing it, and latest deploy within last 60 minutes.

Rollback command (ECS example):
```bash
aws ecs update-service --cluster swifgy-prod --service api --task-definition swiggy-api:PREVIOUS_STABLE_VERSION
```
Warning: Never rollback database schema migrations. If a schema change is causing issues, consult `#db-oncall` for safe mitigation (feature toggles, read-only mode).

---

## STEP 5 - POSTMORTEM (Within 24 hours)

Template (fillable):
- **Title:** Short descriptive title
- **Incident lead:** Name + contact
- **Timeline:** Timestamps (UTC) with one-line events (use CloudWatch logs)
- **Root cause:** One sentence (the deepest cause)
- **Impact:** #users affected, duration, estimated revenue loss (use ₹4.2 crore/minute)
- **Detection:** How incident was detected (alarm/Slack/PagerDuty)
- **What went well:** Actions that helped recovery
- **What went wrong:** Gaps in monitoring/process/config
- **Action items:** Numbered list with owner, due date, priority
- **Follow-ups:** Links to PRs, dashboards, runbook updates

Postmortem owner must file an action item for each missing alarm or unclear step in this runbook.

---

## Quick Recovery Checklist (for on-call)

1. Check `RDS->DatabaseConnections` and `ALB->5xx`.
2. If DB connections near max, terminate the top 5 longest queries and pause order intake.
3. If ALB P99 high and CPU > 80%, scale app ASG and enable feature flags to reduce load.
4. If SQS backlog, scale workers or pause order creation.
5. Notify stakeholders: `#oncall-prod`, `#eng-leads`, `#ops`.
6. After recovery, run postmortem template and assign action items.

---

## Contacts

- PagerDuty: `swifteats-prod` (primary)
- Slack channels: `#oncall-prod`, `#platform-oncall`, `#payments-oncall`, `#db-oncall`
- Escalation: CTO (if >30m outage or revenue impact > ₹10 crore)


