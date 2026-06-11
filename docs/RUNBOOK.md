# Incident Runbook - SwiftEats

Purpose: give a junior engineer a clear, step-by-step playbook for detecting, triaging, fixing, and documenting a peak-event outage.

## STEP 1 - DETECT

Required CloudWatch alarms:

- Critical: `ALB/HTTPCode_Target_5XX_Count` > 5% for 2 minutes
- Critical: `ALB/TargetResponseTime` P99 > 2 seconds for 2 minutes
- Critical: `RDS/DatabaseConnections` > 80% of `max_connections` for 1 minute
- Warning: `EC2/CPUUtilization` > 80% on any API instance for 3 minutes
- Warning: `ElastiCache/EngineCPUUtilization` > 75% for 3 minutes
- Warning: `ElastiCache/BytesUsedForCache` > 75% for 3 minutes
- Warning: `SQS/ApproximateNumberOfMessagesVisible` > 10,000 for 5 minutes
- Warning: custom metric `PromoBudget/RemainingPercent` < 10%

Each alarm must page the primary on-call, post to `#oncall-prod`, and create a PagerDuty incident.

## STEP 2 - TRIAGE

Use this order. The first red dashboard is the root cause:

1. Check `RDS -> DatabaseConnections`.
   - If above 80%, go to Step 3a.
2. Check `ALB -> TargetResponseTime` and `EC2 -> CPUUtilization` across all API nodes.
   - If P99 is above 2 seconds and CPU is high, go to Step 3b.
3. Check `ElastiCache -> CacheHitRate` and `CacheMissRate`.
   - If miss rate is above 50%, go to Step 3c.
4. Check `SQS -> ApproximateNumberOfMessagesVisible` and `ApproximateAgeOfOldestMessage`.
   - If depth is above 50,000 or oldest age keeps rising, go to Step 3d.
5. If none are red, check CloudFront origin errors and application logs for payment gateway timeouts or promo failures.

Post one line in the incident channel: likely cause, evidence, and next action.

## STEP 3 - RESPOND

### 3a: DB connection pool exhausted

Check:

```bash
psql "host=<primary-db> user=<admin> dbname=<app>" \
  -c "SELECT pid, state, now()-query_start AS age, query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY age DESC LIMIT 20;"
```

Actions:

1. Kill only clearly stuck sessions.

```sql
SELECT pg_terminate_backend(<pid>);
```

2. Pause new order intake with a feature flag or ALB rule if the pool keeps climbing.
3. If the database is under-provisioned, move writes to the primary only and keep reads on replicas.

Success looks like `DatabaseConnections` dropping below 60% within 5 minutes and `ALB 5xx` falling below 1%.

Owner: `#db-oncall` with help from `#platform-oncall`.

### 3b: Compute saturation

Check:

- `EC2/CPUUtilization` on every API instance
- `ALB/HealthyHostCount`
- instance logs for OOM or process restarts

Actions:

```bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name swiggy-api-asg \
  --desired-capacity 20
```

If the spike is mostly asset traffic, verify CloudFront is serving images correctly. If not, temporarily block non-critical heavy endpoints.

Success looks like CPU under 70% and P99 latency below 500ms.

Owner: `#app-oncall` with `#platform-oncall` support.

### 3c: Redis cache miss spike

Check:

- `ElastiCache/CacheMissRate`
- `ElastiCache/EngineCPUUtilization`
- recent deploys that could have flushed cache keys

Actions:

1. Roll back a bad deploy if the cache was accidentally invalidated.
2. Warm the cache on hot menu keys.
3. If needed, add Redis nodes temporarily.

```bash
aws elasticache modify-replication-group \
  --replication-group-id swiggy-redis \
  --apply-immediately
```

Success looks like cache hit rate above 80% and DB read traffic dropping.

Owner: `#platform-oncall`.

### 3d: Payment queue backed up

Check:

- `SQS/ApproximateNumberOfMessagesVisible`
- `SQS/ApproximateAgeOfOldestMessage`
- payment worker logs

Actions:

```bash
aws ecs update-service \
  --cluster swiggy-prod \
  --service payment-workers \
  --desired-count 10
```

If workers are failing because the gateway is slow, retry with backoff and push failures to the DLQ after the configured retry limit.

Success looks like queue depth falling and message age staying under 2 minutes.

Owner: `#payments-oncall`.

## STEP 4 - ROLLBACK

Rollback only application code when all of these are true:

- 5xx rate is above 20% for more than 5 minutes
- the incident is not caused by an external dependency
- a deploy happened in the last 2 hours

Rollback command:

```bash
aws ecs update-service \
  --cluster swiggy-prod \
  --service api \
  --task-definition swiggy-api:PREVIOUS_STABLE_VERSION
```

Warning: never roll back a database schema in an incident. Use feature flags or read-only mode instead.

## STEP 5 - POSTMORTEM

Fill this template within 24 hours:

- Title: short incident name
- Incident lead: name, team, contact
- Timeline: ordered list with UTC timestamps
- Root cause: the single deepest technical cause
- Impact: duration, affected users, estimated loss
- Detection: which alarm or report fired first
- What worked: actions that helped recovery
- What failed: gaps in monitoring, code, or process
- Action items: numbered list with owner and due date
- Follow-ups: links to fixes, dashboards, and PRs

## Final check

If a first-year engineer can follow the steps above without asking what to do next, the runbook is ready.
1. Check `RDS->DatabaseConnections` and `ALB->5xx`.

2. If DB connections near max, terminate the top 5 longest queries and pause order intake.

3. If ALB P99 high and CPU > 80%, scale app ASG and enable feature flags to reduce load.
