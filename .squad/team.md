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

- **Project:** srebot-team - Agentic SRE Team
- **Created:** 2026-04-15
- **Requested by:** sddev12
- **Team Theme:** Norse Gods and Goddesses

### Scope
Multi-cloud infrastructure management spanning AWS, Azure, and GCP. Systems run on Kubernetes clusters with microservices architectures, managed via Terraform IaC, and deployed through CI/CD pipelines in both Azure DevOps and GitHub Actions.

### SRE Pillars Owned
1. **Incident Response & On-Call Management** — Freya (lead), supported by all
2. **Infrastructure Automation & Provisioning** — Thor (lead), Loki (automation)
3. **Monitoring, Alerting & Observability** — Sif (lead)
4. **Reliability Engineering & SLOs** — Odin (lead), supported by all
5. **Capacity Planning & Performance Tuning** — Tyr (lead)
6. **Disaster Recovery & Runbooks** — Loki (lead), Idun (documentation)
7. **Security & Vulnerability Patching** — Heimdall (lead)
8. **Documentation & Knowledge Management** — Idun (lead)
9. **Full-Stack Application-Infrastructure Integration** — Vidar (lead)

### Technology Stack
- **Container Orchestration:** Kubernetes (EKS, AKS, GKE)
- **Infrastructure as Code:** Terraform, CloudFormation
- **Containerization:** Docker
- **CI/CD:** GitHub Actions, Azure DevOps Pipelines
- **Cloud Platforms:** AWS, Azure, GCP
- **Monitoring & Observability:** Prometheus, Datadog, New Relic (platform TBD)
- **Security:** Vulnerability scanning, patch management, secrets management

### Team Authority
- Odin coordinates all work and maintains SRE strategy
- Freya leads incident response
- All agents report decisions, learnings, and blockers to Odin
- Manual task assignment via GitHub issues labeled `squad:{agent-name}`
- No auto-triage (manual workflow)

