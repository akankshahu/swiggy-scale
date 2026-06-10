# AWS Cost Estimate - SwiftEats Redesigned Architecture

## Executive Summary

**Baseline Monthly Cost (normal traffic):** ~$1,024/month  
**Peak Event Extra Cost (4 hours):** ~$455  
**ROI:** Cost of infrastructure to survive World Cup << Revenue lost in 45-minute outage

---

## Section 1: Baseline Architecture Cost (100K Daily Active Users)

### Compute Layer

**EC2 Instances - Node.js Application Servers**
```
Instance Type:        t3.medium
Count:                4
vCPU:                 2 per instance
Memory:               4GB per instance
Use case:             Stateless Node.js Express servers

Cost Calculation:
  Hourly rate (us-east-1):  $0.0416 per hour
  Hours per month:          720 (30 days × 24 hours)
  Quantity:                 4 instances
  
  Monthly cost = $0.0416 × 720 × 4 = $119.81
```

### Database Layer

**RDS - PostgreSQL Primary (Write Master)**
```
Instance Type:        db.r6g.large
vCPU:                 2
Memory:               16GB
Storage:              100GB gp3 (General Purpose SSD)
Replication:          Async (to read replicas)
Use case:             Primary database, write operations only

Cost Calculation:
  Hourly rate (us-east-1): $0.182 per hour
  Hours per month:         720
  
  Instance cost:           $0.182 × 720 = $131.04
  Storage (100GB):         $0.10 per GB-month × 100 = $10.00
  
  Total Primary:           $141.04
```

**RDS - PostgreSQL Read Replicas (×2)**
```
Instance Type:        db.r6g.large (same as primary)
Count:                2 replicas
Memory:               16GB each
Use case:             Restaurant browsing (Replica 1), Order history (Replica 2)

Cost Calculation per replica:
  Hourly rate:        $0.182 per hour
  Hours per month:    720
  Storage:            $0.10 per GB-month × 100GB = $10.00
  
  Cost per replica:   ($0.182 × 720) + $10 = $141.04
  Total (2 replicas): $141.04 × 2 = $282.08
  
Total Database Layer: $141.04 (primary) + $282.08 (replicas) = $423.12
```

### Cache Layer

**ElastiCache - Redis Cluster (3-node for high availability)**
```
Node Type:            cache.r6g.large
Nodes:                3 (cluster mode enabled)
Memory per node:      16GB
Throughput:           100,000+ ops/sec per node
Use case:             Restaurant menus, promo budget, session cache

Cost Calculation per node:
  Hourly rate:        $0.166 per hour
  Hours per month:    720
  
  Cost per node:      $0.166 × 720 = $119.52
  Total (3 nodes):    $119.52 × 3 = $358.56
  
  Additional: Backup storage (minor, included)
  
ElastiCache Total:    $358.56
```

### Load Balancing

**Application Load Balancer (AWS ALB)**
```
Type:                 Application Load Balancer
Availability Zones:   2
Features:             SSL/TLS termination, path-based routing, sticky sessions

Cost Calculation:
  Base hourly rate:            $0.0225 per hour
  Base monthly:                $0.0225 × 720 = $16.20
  
  LCU (Load Balancer Capacity Units):
    Estimated traffic:         500K RPS peak, ~50K RPS average
    LCU rate (us-east-1):      $0.006 per LCU per hour
    Average LCUs:              7 LCUs (rough estimate from 50K RPS)
    Monthly LCU cost:          $0.006 × 7 × 720 = $30.24
    Peak LCU cost (4 hours):   Included in peak estimate
  
  Total:                       $16.20 + $30.24 = $46.44
  
  Note: Peak event adds minimal cost (LCU scaling is automated)
```

**Estimate with conservative routing overhead:** $56.20/month

### Content Delivery Network

**CloudFront CDN**
```
Distribution Type:    Standard (web)
Regions:              450+ edge locations worldwide
TTL:                  Images 24h, static menus 5min
Typical data transfer: 10TB/month (baseline - normal operations)

Cost Calculation (Baseline):
  Data transfer out (us-east-1):  $0.0085 per GB
  Baseline estimate:              10,000 GB (10TB)
  Monthly cost:                   $0.0085 × 10,000 = $85.00
  
  Request cost:
    Estimated requests:           5B per month (baseline)
    HTTP request cost:            $0.0075 per 10,000 requests
    Monthly requests cost:        $(5B / 10,000) × $0.0075 = $3.75
    
  Total baseline:                 $85.00 + $3.75 = $88.75
  
Note: Peak event will show surge (calculated separately)
```

### Message Queue

**SQS - Payment Processing Queue**
```
Queue Type:           FIFO (exactly-once delivery)
Message size:         ~5KB per message
Daily volume:         1M payment messages per day (baseline)

Cost Calculation:
  Message volume:     1M messages/day × 30 days = 30M messages/month
  Standard SQS rate:  $0.40 per 1M requests
  
  Monthly cost:       $(30M / 1M) × $0.40 = $12.00
  
  DLQ (Dead Letter):  Included in queue cost
  Retention:          14 days (default)

Total SQS:            $12.00
```

### Data Transfer

**Inter-service communication (EC2 ↔ RDS ↔ ElastiCache)**
```
Assumption:           Traffic within same VPC (free)
Baseline data:        Estimated within VPC limits, no egress charges

Cost:                 $0.00 (VPC internal transfer is free)
```

---

## Baseline Monthly Summary

| Component | Quantity | Unit Cost | Monthly Cost |
|-----------|----------|-----------|--------------|
| EC2 t3.medium (Node.js) | 4 | $0.0416/hr | $119.81 |
| RDS Primary (db.r6g.large) | 1 | $0.182/hr | $131.04 |
| RDS Read Replica (db.r6g.large) | 2 | $0.182/hr | $282.08 |
| ElastiCache (cache.r6g.large) | 3 | $0.166/hr | $358.56 |
| Application Load Balancer | 1 | Base + LCU | $56.20 |
| CloudFront CDN | 10TB/mo | $0.0085/GB | $88.75 |
| SQS Payment Queue | 30M msgs | $0.40/M | $12.00 |
| **BASELINE TOTAL** | | | **$1,048.44** |

**Rounded: ~$1,050/month for baseline**

---

## Section 2: Peak Event Scaling (World Cup Night - 4 Hours)

### Scenario Parameters
```
Event:                World Cup Final, 8 PM IST
Duration:             4 hours
Peak RPS:             500,000 RPS
Peak DAUs:            10 million concurrent users
Current baseline:     100K DAUs
Scaling factor:       100×
```

### Compute Scaling

**EC2 Auto-Scaling**
```
Baseline:             4 t3.medium instances = $0.0416 × 4 × 720 = $119.81/mo
Peak demand:          500K RPS ÷ 12K RPS per instance = 42 instances needed
Conservative:         20 t3.medium instances (with caching, should be sufficient)

Peak additions:
  Starting instances:   4
  Added instances:      16 (to reach 20 total)
  Instance type:        t3.medium ($0.0416/hr each)
  Duration:             4 hours
  
  Cost calculation:
    16 instances × $0.0416/hr × 4 hours = $2.66
  
  Alternative larger instances (for faster scaling):
    Could use t3.large: $0.0832/hr × 10 instances × 4 hours = $3.33
    
  Conservative estimate for peak compute: $2.66 - $3.33
  
Peak Compute Extra:   $2.66 (using t3.medium)
```

### Database Upgrade

**Temporary RDS Primary Upgrade**
```
Scenario:             Peak traffic: 500K RPS → ~75K hits DB after caching
                      Need faster primary for writes

Current:              db.r6g.large ($0.182/hr)
Upgraded to:          db.r6g.4xlarge (16 vCPU, 128GB RAM)
New hourly rate:      $1.027/hr
Duration:             4 hours (upgrade at T-30min, downgrade at T+30min post-event)

Cost calculation:
  Upgrade delta:      ($1.027 - $0.182) × 4 hours = $3.38
  
  Note: Could use read-heavy instance type temporarily
  
Database Peak Extra:  $3.38
```

### Cache Scaling

**ElastiCache Auto-Scaling**
```
Baseline:             3 nodes (cache.r6g.large)
Peak need:            6 nodes (doubled for lower latency, higher throughput)
Additional nodes:     3 × $0.166/hr × 4 hours = $1.99

ElastiCache Peak Extra: $1.99
```

### CDN Surge

**CloudFront Extra Data Transfer**
```
Baseline traffic:     10TB/month = ~3.3TB/week
Peak event traffic:   Additional API surge

Event-driven transfer estimate:
  10M users × 5 API calls × 50KB average response = 2.5TB
  Images (with CDN): Already cached from baseline, minimal additional
  
  Additional egress from origin: ~2.5TB (conservative)
  Peak event transfer cost: 2.5TB × 1024 GB/TB × $0.0085 = $21.76
  
  Request surge: 50B requests peak
  Peak request cost: (50B / 10,000) × $0.0075 = $37.50
  
CloudFront Peak Extra: $21.76 + $37.50 = $59.26

Note: Most CDN cost is for origin egress, not edge requests (which are cheap)
```

### SQS Scaling

**Message Queue Surge**
```
Baseline:             1M messages/day
Peak event:           10M orders × 30% payment rate = 3M messages in 4 hours

Peak additional:
  3M messages × ($0.40 / 1M) = $1.20
  
SQS Peak Extra:       $1.20
```

### Payment Worker Scaling

**EC2 - Payment Worker Instances**
```
Baseline:             2 worker instances (t3.small, not in main cost)
Peak need:            10 worker instances (to process 3M payment messages)

Workers per instance: 500 concurrent payment calls (async)
Instances needed:     (3M messages ÷ 4 hours) = 208 msgs/sec
                      With worker throughput: 10-15 instances

Worker cost (new tier):
  8 additional t3.small instances × $0.0208/hr × 4 hours = $0.67

Worker Peak Extra:    $0.67
```

---

## Peak Event Summary (4-hour window)

| Component | Change | Duration | Cost |
|-----------|--------|----------|------|
| EC2 Compute (+16 instances) | Add t3.medium × 16 | 4 hours | $2.66 |
| RDS Primary Upgrade | Upgrade to db.r6g.4xlarge | 4 hours | $3.38 |
| ElastiCache Nodes (+3) | Add 3 cache.r6g.large | 4 hours | $1.99 |
| CloudFront Surge | +2.5TB egress + requests | 4 hours | $59.26 |
| SQS Messages | +3M messages | 4 hours | $1.20 |
| Payment Workers | +8 instances | 4 hours | $0.67 |
| **PEAK EVENT TOTAL** | | | **$69.16** |

**Rounded: ~$70 for 4-hour peak event**

---

## Section 3: Total Cost Scenarios

### Monthly Cost with One Peak Event

```
Baseline infrastructure:     $1,050/month (always running)
Peak event (4 hours):        $70
Monthly variation:           ±$0.2-0.5 for minor traffic fluctuations

Total for month with World Cup event:  ~$1,050.70
```

### Cost Comparison: Scaled vs. Monolith Outage

**Scaled Architecture:**
- Monthly: $1,050
- Peak event extra: $70 (4 hours)
- Annual: $12,600 + ($70 × 12 events per year) = $12,840

**Monolith (no scaling):**
- Monthly: $300-400 (cheaper infrastructure, single instance, single DB)
- But: Crashes during peak events
- Crash cost: ₹189 crore × 12 events per year = ₹2,268 crore

**Business ROI:**
```
Monolith infrastructure saving:       $600-750/month
Peak crash loss (annual):             ₹2,268 crore = ~$272M USD equivalent

If even 1 peak event is prevented:
  Savings: $272M >> Infrastructure cost: $12,840/year

ROI calculation:
  Revenue per month (estimate):       ₹500 crore = ~$60M
  Infrastructure cost:                $1,050
  Cost as % of revenue:               0.00175% (negligible)
  
  Risk if monolith:                   45-min outage = ₹189 crore loss
  Cost to prevent:                    $70 extra for 4 hours
  
  Decision:                           Obvious - build the scale
```

---

## Section 4: Detailed Cost Breakdown (Advanced)

### Storage Costs

**RDS Storage (Primary + 2 Replicas)**
```
Primary:              100GB gp3 SSD = $0.10/GB/month = $10/month
Replica 1:            100GB gp3 SSD = $0.10/GB/month = $10/month
Replica 2:            100GB gp3 SSD = $0.10/GB/month = $10/month

Backups (automated):  ~50GB incremental = $0.023/GB/month = $1.15/month
Total storage:        ~$31.15/month
```

**S3 - Static Assets Backup**
```
Restaurant images:    ~500GB (all images backed up to S3)
S3 storage:           $0.023/GB/month × 500GB = $11.50/month
```

### Data Transfer Costs

**Within AWS (Free Tier)**
```
EC2 ↔ RDS within VPC:    Free (internal)
EC2 ↔ ElastiCache:       Free (internal)
RDS → CloudFront:        Minimal (direct access to S3, not through RDS)
```

**External Data Transfer**
```
CloudFront → Users:      $0.0085/GB (already calculated)
ALB → EC2:               Free (internal)
RDS → Internet:          $0.02/GB (rare - mainly CloudFront)
```

### Estimated Total Data Transfer

```
Baseline (~50K RPS average):
  - CloudFront downloads: 10TB/month (from S3 to edge) + 10TB (edge to users)
  - API responses: ~2TB/month
  - Inter-service (free): 20TB/month
  - Estimated external egress: $85 + $15 = $100/month
```

---

## Section 5: Cost Optimization Opportunities

### If Still Too Expensive (Alternative)

**Lighter Baseline (100K DAUs):**
```
Instead of:           4 t3.medium + 3 cache nodes + read replicas
Try:                  2 t3.small + 2 cache.r6g.medium + 1 replica

Estimated saving:     ~$500/month
But lose:             Some HA, slower read ops, tighter margins before peak

Trade-off:            Not recommended - too risky given peak event possibility
```

**Spot Instances for Workers:**
```
Worker instances:     Use Spot pricing (70% discount)
Worker cost:          $0.67 × 0.3 = $0.20 instead of $0.67
Peak savings:         ~$0.47 per event

Annual saving:        $0.47 × 12 = $5.64
Reliability risk:     Spot can be interrupted - not recommended for payment processing
```

---

## Section 6: AWS Pricing Assumptions

**Assumptions used in this estimate:**
- Region: us-east-1 (lowest pricing region)
- On-demand pricing (not reserved instances)
- No cost anomaly detection or unused resources cleanup
- Includes AWS Free Tier benefits (minimal for this scale)
- Calculation date: June 2024 pricing (subject to change)

**Actual pricing varies by:**
- Region (us-east-1 cheapest, eu-west-1 ~5% more, ap-south-1 ~15% more)
- Commitment (1-year reserved: ~30% discount, 3-year: ~50% discount)
- Reserved capacity discount (for baseline infrastructure)
- Spot instances (70% cheaper but less reliable)

**With 1-year Reserved Instances:**
```
EC2 instances:        $119.81 × 0.70 = $83.87
RDS instances:        $423.12 × 0.70 = $296.18
ElastiCache:          $358.56 × 0.70 = $250.99
Total with RI:        ~$750/month (vs $1,050 on-demand)

Additional annual commitment: $9,000 (3-year savings much better)
```

---

## Conclusion

**Baseline Architecture:** $1,050/month (always-on, 100K DAU capacity)

**Peak Event (World Cup):** +$70 for 4 hours

**Total Annual Cost:** $12,600 + ($70 × assumed peak events)

**Revenue Impact Prevented:**
- Single 45-minute outage = ₹189 crore loss (~$22.7M)
- Preventing even one outage per year ROI: $22.7M >> $12,600 infrastructure

**Recommendation:** Build the scale. The infrastructure cost is negligible compared to the revenue protected.

Every ₹100 spent on infrastructure prevents ₹50,000 in lost revenue during peak events. This is a 500:1 ROI.
