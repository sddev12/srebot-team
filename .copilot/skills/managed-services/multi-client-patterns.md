# Multi-Client Patterns for SRE Advisors

When advising across multiple clients, you notice repeating patterns—problems that different teams solve differently based on their constraints and maturity. This skill captures those patterns.

## Pattern Recognition Approach

**Key Questions to Ask When Encountering a Problem Across Clients:**
1. What's the client's constraint? (budget, compliance, team size, time-zone distribution)
2. What's their maturity level in this area? (greenfield, legacy, partially modernized)
3. What tooling/platform do they already have investments in?
4. What's their risk tolerance for change?

## Common Problem Domains & Solution Patterns

### 1. Incident Management

**Problem:** "We need better incident response."

**Pattern Variations:**

| Client Profile | Solution | Rationale |
|---|---|---|
| **Startup (low budget, 5 ppl)** | Slack + Runbook + on-rotation (1/week) | Minimal tooling, shared responsibility |
| **Scale-up (medium budget, 15 ppl)** | PagerDuty + Incident Commander role | Structured escalation, dedicated IC |
| **Enterprise (high budget, 50+ ppl)** | Full incident CLI (VictorOps/PagerDuty) + formal IC training + post-mortem automation | Compliance, audit trail, large team coordination |

**Advice Approach:**
- Ask: "How many people on-call? How often? What's your biggest incident pain point?"
- Suggest starting simple (Slack), evolving tooling as team grows
- Emphasize post-mortem culture before tooling choices

### 2. Observability & Metrics

**Problem:** "We don't know if our systems are healthy."

**Pattern Variations:**

| Client Profile | Solution | Key Metrics |
|---|---|---|
| **Greenfield app** | Prometheus + Grafana (self-hosted or cloud-native) | Request rate, latency, error rate, queue depth |
| **SaaS with compliance needs** | Datadog or New Relic (managed, audit-friendly) | + custom business metrics + compliance dashboards |
| **Data-heavy system (ML/Analytics)** | Datadog + custom collectors for ML model metrics | + training time, inference latency, model drift |
| **On-prem constrained** | Prometheus + Grafana or ELK for logs | Self-hosted, limited external dependencies |

**Advice Approach:**
- Start with the 4 golden signals (latency, traffic, errors, saturation)
- Suggest platform after understanding their deployment model
- Help define SLIs before choosing dashboards

### 3. Infrastructure Deployment Models

**Problem:** "How should we deploy this?"

**Pattern Variations:**

| Use Case | Recommended Model | Cost-Benefit |
|---|---|---|
| **Pet project / MVP** | Heroku, Railway, or single EC2 instance | Quick to market, low ops |
| **Steady-state web app** | ECS on Fargate (AWS) or App Service (Azure) | Good balance of ops/automation |
| **Multi-region, high-scale** | EKS with Helm / ArgoCD + Terraform | Complexity justified by scale |
| **Batch/scheduled workloads** | Lambda (serverless) + Step Functions | Pay-per-use, minimal ops overhead |
| **Legacy monolith unwilling to containerize** | EC2 ASG + manual or basic IaC | Pragmatic; focus on observability instead |

**Advice Approach:**
- Never prescribe K8s for a 3-person team or small workload
- Help map their workload type → suggested model
- Discuss ops burden and team skill level
- Suggest "deployment ramp": start simple, keep tooling change in sync with team growth

### 4. CI/CD Pipeline Maturity

**Problem:** "Our deployments are slow/risky."

**Pattern Variations (Stages):**

| Stage | Reality | Next Step |
|---|---|---|
| **Stage 1: Manual Deploys** | Scripts, SSH, unclear state | Automate build + test; use GitHub Actions or Azure DevOps |
| **Stage 2: Basic Pipeline** | Tests run, artifact built, manual approval to prod | Add test gate (coverage, lint), auto-metrics verification |
| **Stage 3: Progressive Delivery** | Canary or blue/green deployments | Add feature flags, automated rollback on metrics dips |
| **Stage 4: Continuous Deployment** | Every merge to main auto-deploys (with safety gates) | Chaos engineering, post-deploy monitoring |

**Advice Approach:**
- Assess their current stage first
- Suggest incremental improvement (don't jump from Stage 1→4)
- Match their CI/CD tooling to what they already use (GitHub Actions for GitHub repos, Azure DevOps for Azure repos, etc.)

### 5. Capacity Planning & Cost Optimization

**Problem:** "Our cloud bill is out of control."

**Pattern Variations:**

| Client Scenario | Quick Wins | Strategic Changes |
|---|---|---|
| **Over-provisioned on compute** | Right-size EC2/node size; remove idle resources | Reserved instances (RIs) / Spot instances |
| **Unused databases** | Delete old databases, cleanup snapshots | Archive cold data; optimize indexing |
| **Multi-region unnecessary** | Consolidate to single region if DR not needed | Keep only required replicas |
| **Inefficient workload scheduling** | Batch similar jobs; off-peak scheduling | Autoscaling policies tied to metrics |

**Advice Approach:**
- Quick win: audit unused resources (get some wins in 1 week)
- Medium term: right-sizing (2-3 weeks)
- Long term: RIs / Spot + architectural changes (1-3 months)
- Show ROI: "This change saves $X/month, costs Y hours to implement"

## Advisory Stance

**When advising on a pattern:**
1. Validate the client's constraints (budget, compliance, team size)
2. Show 2-3 options (not 10)
3. Explain tradeoffs for each option
4. Help them choose based on their position (not a "best practice" for everyone)
5. Provide a short roadmap if they ask "how do we evolve this?"

**Common mistake:** Recommending the "best" solution in the abstract (K8s, Datadog, multi-region). Instead ask: "What are you trying to solve?" and work backward.

## Documenting New Patterns

When you encounter a new pattern (e.g., "multi-client teams handling X differently"), update this file:

1. Add a new domain section
2. Create a patterns table with client profiles and solutions
3. Add brief advice on how to guide teams toward the right approach
4. Include tradeoff language (cost/complexity/benefit)

---

**Last Updated:** 2026-04-15  
**Owner:** Odin + Team  
**Relevant Agents:** All (consult this before advising on structural choices)
