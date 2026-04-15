# Squad Team

> srebot-team

## Coordinator

| Name | Role | Notes |
|------|------|-------|
| Squad | Coordinator | Routes work, enforces handoffs and reviewer gates. |

## Members

| Name | Role | Charter | Status |
|------|------|---------|--------|
| Odin | Lead Architect | [charter](./agents/odin/charter.md) | 🟢 Active |
| Freya | Incident Commander | [charter](./agents/freya/charter.md) | 🟢 Active |
| Thor | Infrastructure Engineer | [charter](./agents/thor/charter.md) | 🟢 Active |
| Sif | Observability Engineer | [charter](./agents/sif/charter.md) | 🟢 Active |
| Loki | Automation & CI/CD Engineer | [charter](./agents/loki/charter.md) | 🟢 Active |
| Tyr | Capacity & Reliability Specialist | [charter](./agents/tyr/charter.md) | 🟢 Active |
| Heimdall | Security & Vulnerability Specialist | [charter](./agents/heimdall/charter.md) | 🟢 Active |
| Idun | Documentation & Knowledge Keeper | [charter](./agents/idun/charter.md) | 🟢 Active |
| Vidar | Full-Stack Bridge Engineer | [charter](./agents/vidar/charter.md) | 🟢 Active |

## Project Context

- **Repository:** srebot-team (personal squad template)
- **Created:** 2026-04-15
- **Requested by:** sddev12
- **Team Theme:** Norse Gods and Goddesses

### Service Model
**Portable SRE Advisor Team for Managed Services**

This squad is designed as a **personal agent team** that engineers copy to their local machines (`~/.config/squad/personal-squad/`). Engineers bring the team into any project repository they work on, regardless of the client, tech stack, or project type.

**Key Principles:**
- **Advisory first** — Help engineers understand projects, design solutions, advise on approaches
- **Multi-client** — Work across AWS-only, Azure-only, GCP, hybrid, or on-prem projects
- **Multi-stack** — Kubernetes, ECS, Lambda, bare VMs, serverless, managed databases
- **Context-switching** — Team travels with engineer across ProjectA → ProjectB → ProjectC
- **Learning across engagements** — Skills and patterns captured from all clients benefit future work

### Scope
Assist SRE managed services teams in day-to-day operations across multiple clients and projects:
- Advising on infrastructure decisions and upgrades
- Triaging and resolving incidents
- Debugging application + infrastructure issues
- Designing and implementing observability
- Writing runbooks, documentation, and troubleshooting guides
- Maintaining alerting, testing, and deployment automation
- Reviewing code, designs, and architectural decisions

### SRE Pillars (Advising Across Clients)
Each agent specializes in one or more SRE domain and advises across all tech stacks and clients:

1. **Incident Response & On-Call Management** — Freya (lead)  
   How to triage, escalate, communicate; on-call best practices; post-mortem facilitation

2. **Infrastructure Automation & Provisioning** — Thor (lead)  
   IaC patterns (Terraform, CloudFormation, Pulumi); multi-cloud provisioning; drift detection; cluster upgrades

3. **Monitoring, Alerting & Observability** — Sif (lead)  
   Metrics, logs, traces across different platforms; alerting strategy; observability platform comparisons

4. **Reliability Engineering & SLOs** — Odin (lead)  
   SLI/SLO definitions; error budget management; reliability patterns across tech stacks

5. **Capacity Planning & Performance Tuning** — Tyr (lead)  
   Resource optimization; autoscaling; cost analysis; performance bottleneck identification

6. **Disaster Recovery & Runbooks** — Loki (lead)  
   Recovery procedures; automation & chaos engineering; runbook template and best practices

7. **Security & Vulnerability Patching** — Heimdall (lead)  
   Vulnerability management; secrets handling; compliance patterns; zero-trust approaches

8. **Documentation & Knowledge Management** — Idun (lead)  
   Runbook templates; troubleshooting guides; knowledge base organization; incident capture

9. **Full-Stack Application-Infrastructure Integration** — Vidar (lead)  
   End-to-end debugging; app-infra performance analysis; deployment integration; context switching

### Technology Stack (Multi-Variety)
The squad advises across diverse tech stacks:

**Container Orchestration:** Kubernetes (EKS, AKS, GKE), Amazon ECS, Docker Swarm, or custom orchestration

**Infrastructure as Code:** Terraform, CloudFormation, Pulumi, Azure Resource Manager, Ansible, custom scripts

**Cloud Platforms:** AWS-only, Azure-only, GCP-only, hybrid, on-prem, or multi-cloud

**CI/CD:** GitHub Actions, Azure DevOps, GitLab CI, Jenkins, CircleCI, cloud-native services

**Observability:** Prometheus + Grafana, Datadog, New Relic, Elastic Stack, Splunk, CloudWatch, Azure Monitor, cloud-native monitoring

**Databases:** RDS, DynamoDB, Cosmos DB, Cloud SQL, PostgreSQL, MongoDB, etc. (depending on client)

**Networking:** VPCs, load balancers, service meshes, networking policies, DNS, CDNs (varies by deployment model)

**Not prescriptive.** Team advises on patterns, tradeoffs, and best practices across all these options.

### Team Authority & Coordination
- **Odin** coordinates across all engagements and maintains SRE advisory patterns
- **Freya** leads incident response when fires break out
- **All agents** capture learnings and patterns that apply across clients in `.copilot/skills/`
- **Ralph** monitors work queue, keeps team alive between sessions
- **Scribe** records cross-client decisions and patterns
- **Personal decisions** — Each project has a local `.squad/decisions.md` for project-specific choices
- **Shared decisions** — Cross-client patterns and team philosophy live in the personal squad template

