# Multi-Stack Decision Guide: Navigating Diverse Tech Stacks

When advising across multiple clients, you'll encounter different deployment models, observability platforms, IaC tools, and CI/CD systems. This skill guides you through making recommendations when the client's chosen stack differs from what you might have chosen in isolation.

## The Core Principle

**Constraint-driven, not prescriptive.**

Your recommendation depends on the client's:
- **Budget** (startup vs. enterprise spending)
- **Team size and skill** (5 engineers vs. 100)
- **Deployment model** (greenfield, legacy monolith, microservices)
- **Compliance needs** (unregulated vs. highly regulated)
- **Existing investments** (already bought Datadog license, already know Terraform)

**Never recommend:** "Kubernetes is the best" or "use Datadog everywhere"

**Always recommend:** "Given your constraints, here are 3 options with tradeoffs"

## Stack Categories & Decision Trees

### 1. Deployment & Orchestration

**Question: How should we run our workloads?**

**Decision tree:**

```
Do you have a container image? (Docker)
├─ NO → Consider: Heroku, App Service, Lambda, VMs
├─ YES → How many instances?
   ├─ 1-3 (simple) → Consider: Docker Compose, single VM, Docker Swarm
   ├─ 3-10 (medium) → Consider: ECS Fargate, App Service Containers, simple K8s
   └─ 10+ (large) → Consider: EKS, AKS, GKE, managed K8s

Are you multi-region or multi-cloud?
├─ NO → Use managed service (ECS, App Service, Heroku)
└─ YES → Use portable orchestration (Kubernetes)

What's your operational burden tolerance?
├─ HIGH (team of ops engineers) → Kubernetes is fine
├─ MEDIUM (1-2 ops people) → ECS or App Service
└─ LOW (engineers want to write code, not ops) → Heroku, Lambda, Render
```

**Examples:**

| Client | Stack | Reasoning |
|--------|-------|-----------|
| **Seed-stage startup, 3 engineers** | Single Ubuntu VM or Heroku | Speed to market, minimal ops |
| **Series B, 20 engineers, AWS-locked** | ECS Fargate + ALB + RDS | Good balance, AWS-native, less ops than K8s |
| **Enterprise, 100+ engineers, multi-cloud** | EKS + Helm + FluxCD | Portability justified by scale |
| **Fintech, regulated, 15 engineers** | ECS + private subnets + compliance monitoring | Security/compliance first, ops second |

### 2. Infrastructure as Code (IaC)

**Question: How should we manage infrastructure?**

**Decision tree:**

```
Do you already know Terraform?
├─ YES → Use Terraform (no reason to switch)
├─ NO → Do you use AWS native tooling?
   ├─ YES → Consider CloudFormation (already know syntax, team knows it)
   ├─ MAYBE → Terraform (most portable, industry standard)
   └─ NO → Pulumi (if team knows Python/TypeScript)

Do you need multi-cloud support?
├─ YES → Terraform (or Pulumi)
└─ NO → CloudFormation (if AWS-only), Terraform (universal choice)

How large is your infrastructure?
├─ < 100 resources → Any tool works (cloud console is fine)
├─ 100-500 resources → Terraform or CloudFormation
└─ 500+ resources → Terraform + refactored into modules
```

**Examples:**

| Client | Stack | Reasoning |
|--------|-------|-----------|
| **AWS-only, team knows AWS** | CloudFormation | No context switching, team expertise maximized |
| **AWS + on-prem + future GCP** | Terraform + cloud-agnostic modules | Portability, same language across clouds |
| **Small startup, any stack** | Terraform (or CloudFormation if AWS) | Industry standard, easier to hire for |
| **Team with Python expertise** | Pulumi | Leverage existing language knowledge |

### 3. Observability & Monitoring

**Question: How do we see if things are working?**

**Decision tree:**

```
What's your compliance requirement?
├─ None (startup) → Prometheus + Grafana (self-hosted or cloud-native)
├─ Light (SOC 2) → Datadog or New Relic (managed, audit trail)
└─ Heavy (PCI-DSS, HIPAA) → Datadog (most compliance friendly)

What's your budget per environment?
├─ < $500/month → Prometheus + Grafana (or cloud-native)
├─ $500-$2K/month → Datadog or New Relic
└─ $2K+/month → Datadog with all features

How many services / what complexity?
├─ 1-5 services, simple → CloudWatch (if AWS) or Prometheus
├─ 5-30 services, medium → Datadog or Grafana Cloud
└─ 30+ services, complex → Datadog (best UX for scale)

Do you already have an observability tool?
├─ YES → Optimize it (don't rip and replace)
└─ NO → Choose above
```

**Examples:**

| Client | Stack | Reasoning |
|--------|-------|-----------|
| **Startup, AWS-only, < $500/mo budget** | CloudWatch + custom dashboards | Free/cheap, AWS-native |
| **Small SaaS, SOC 2 compliance, growth phase** | Datadog | Good compliance trail, scales well |
| **Enterprise on-prem, security-first** | Prometheus + Grafana (self-hosted) | Full control, no external dependencies |
| **Data pipeline, ML models, custom metrics** | Datadog | Best custom metric support |

### 4. CI/CD & Deployment Pipelines

**Question: How do we build, test, and deploy?**

**Decision tree:**

```
Where is your code hosted?
├─ GitHub → GitHub Actions (native, no extra tool)
├─ GitLab → GitLab CI (native)
├─ Azure Repos → Azure Pipelines (native)
└─ Other → Jenkins, CircleCI, or hosted solution

How complex are your deployments?
├─ Simple (one repo, one app) → GitHub Actions
├─ Medium (multiple services, staging) → GitHub Actions + ArgoCD or Flux
└─ Complex (multi-tenancy, feature flags, canary) → Advanced tooling

What's your team's DevOps maturity?
├─ New to CI/CD → Hosted solution (GitHub Actions, Azure Pipelines)
├─ Intermediate → Some custom scripts, basic orchestration
└─ Advanced → Custom orchestration, advanced patterns
```

**Examples:**

| Client | Stack | Reasoning |
|--------|-------|-----------|
| **GitHub-hosted repo** | GitHub Actions + basic YAML | Native, free, no lock-in |
| **Complex multi-service, GitHub + AWS** | GitHub Actions + ArgoCD → ECS | GitOps pattern, good UX |
| **Enterprise, strict change control** | Azure Pipelines + approval gates | Compliance-friendly, audit trail |
| **Startup, wants flexibility** | GitHub Actions + Terraform + custom deploy scripts | Full ownership, not vendor-locked |

## When the Client Has Already Chosen

**Situation:** Client says "We use K8s" but they have 3 services and 2 engineers.

**What to do:**
```
✅ Accept the choice ("Okay, K8s it is")
✅ Help them optimize it ("Here's how to reduce K8s complexity...")
✅ Document it in decisions.md ("Why K8s? [their rationale]")
❌ Don't spend energy trying to convince them to switch
❌ Don't suggest "You should have chosen ECS"
```

**Better advisory message:**
```
"I see you chose Kubernetes. 
That's a great choice for multi-cloud or scale.
Given you have 3 services today, let's focus on:
1. K8s cluster operations (cost, updates, security)
2. Keeping deployments simple (Helm + ArgoCD)
3. Observability so you can scale confidently

How can I help you optimize your K8s setup?"
```

## Documentation: Capturing Stack Choices

When a client makes a tech stack choice, document it:

```markdown
# {Client} Tech Stack

**Deployment:** ECS Fargate
**IaC:** CloudFormation
**Observability:** CloudWatch + custom dashboards
**CI/CD:** GitHub Actions + manual approvals
**Database:** RDS PostgreSQL

## Why These Choices?

- **ECS over K8s:** Small team (5 people), AWS-locked contract, simpler operations
- **CloudFormation over Terraform:** AWS-only, team already knows CloudFormation
- **CloudWatch:** Budget constraint, free with AWS, sufficient for their scale
- **GitHub Actions:** Code already on GitHub, native integration saves tool overhead

## Evolution Path

- As team grows to 15+ people, revisit K8s vs. ECS tradeoff
- As multi-region needs grow, consider Terraform for IaC portability
- When budgets increase, consider Datadog for better observability UX at scale
```

Store this in `.squad/decisions.md` so you and the team understand the "why" behind each choice.

## The Anti-Pattern: One True Stack

**Avoid thinking:**
```
❌ "Real SREs use Kubernetes"
❌ "Enterprise always needs Datadog"
❌ "Terraform is always the right choice"
```

**Think instead:**
```
✅ "Kubernetes makes sense for {these constraints}"
✅ "Datadog is good when {these needs exist}"
✅ "Terraform is the right tool when {these requirements align}"
```

---

**Last Updated:** 2026-04-15  
**Owner:** All Agents (especially Odin, Thor, Sif, Loki)  
**Key Principle:** Recommend based on constraints, not ideology
