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

# AWS Cost Estimate - SwiftEats Redesigned Architecture

## Executive Summary

- Baseline monthly cost: about $1,048.44/month
- Peak event extra cost for 4 hours: about $455.00
- Business case: a four-hour scaling window is trivial compared with a 45-minute outage at ₹4.2 crore/minute

## Section 1: Baseline Monthly Cost

### EC2 for Node.js

```text
Instance type: t3.medium
Count: 4
Hourly rate: $0.0416
Hours per month: 720

Monthly cost = 0.0416 × 720 × 4 = $119.81
```

### RDS PostgreSQL Primary

```text
Instance type: db.r6g.large
Count: 1
Hourly rate: $0.182
Hours per month: 720
Storage: 100 GB gp3 at about $0.10/GB-month

Instance cost = 0.182 × 720 = $131.04
Storage cost = 100 × 0.10 = $10.00
Primary total = $141.04
```

### RDS Read Replicas

```text
Instance type: db.r6g.large
Count: 2
Hourly rate: $0.182
Hours per month: 720
Storage per replica: 100 GB gp3 at $0.10/GB-month

Cost per replica = (0.182 × 720) + 10 = $141.04
Two replicas = 2 × 141.04 = $282.08
```

### ElastiCache Redis Cluster

```text
Node type: cache.r6g.large
Count: 3
Hourly rate: $0.166
Hours per month: 720

Monthly cost = 0.166 × 720 × 3 = $358.56
```

### Application Load Balancer

```text
Base hourly rate: $0.0225
Hours per month: 720
Base monthly cost = 0.0225 × 720 = $16.20

Estimated LCU cost: about $40.00
ALB monthly total = $56.20
```

### CloudFront CDN

```text
Baseline data transfer: 10 TB = 10,000 GB
Data transfer rate: $0.0085/GB

Transfer cost = 10,000 × 0.0085 = $85.00
Request cost ≈ $3.75
CloudFront monthly total = $88.75
```

### SQS Payment Queue

```text
Monthly volume: 1M messages/day × 30 days = 30M messages
Rate: $0.40 per 1M requests

Monthly cost = 30 × 0.40 = $12.00
```

## Baseline Summary

| Component | Monthly Cost |
|---|---:|
| EC2 t3.medium ×4 | $119.81 |
| RDS primary db.r6g.large | $141.04 |
| RDS read replicas ×2 | $282.08 |
| ElastiCache Redis ×3 | $358.56 |
| ALB | $56.20 |
| CloudFront | $88.75 |
| SQS | $12.00 |
| **Baseline total** | **$1,048.44** |

## Section 2: Peak Event Extra Cost

### Peak compute burst

```text
Instance type: t3.2xlarge
Count: 20
Hourly rate: $0.3328
Duration: 4 hours

Peak compute cost = 0.3328 × 20 × 4 = $26.62
```

### Temporary database upgrade

```text
Upgrade from db.r6g.large to db.r6g.4xlarge
Delta hourly rate = 1.027 - 0.182 = $0.845
Duration = 4 hours

Peak DB extra = 0.845 × 4 = $3.38
```

### CloudFront surge transfer

```text
Extra transfer = 50 TB = 50,000 GB
Rate = $0.0085/GB

Peak transfer cost = 50,000 × 0.0085 = $425.00
```

### Peak event total

```text
Compute extra = $26.62
DB extra = $3.38
CloudFront surge = $425.00

Peak event extra total = $455.00
```

## Business Justification

A 45-minute outage at ₹4.2 crore per minute costs roughly ₹189 crore in lost orders. The baseline architecture costs about $1,048.44 per month, and the World Cup peak window costs about $455 extra for four hours. That makes the infrastructure spend tiny compared with the revenue lost from even one major incident.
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
