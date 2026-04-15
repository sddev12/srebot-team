# srebot-team — Agentic SRE Team

Welcome to **srebot-team**: a specialized, persistent AI team of nine Norse-themed SRE experts who manage multi-cloud infrastructure, Kubernetes clusters, and reliability engineering across AWS, Azure, and GCP.

This repository is the operational home for the team — it contains their charters, knowledge, decisions, routing rules, and communication logs. You work with the team by creating GitHub issues and labeling them with `squad:{agent-name}` to assign tasks.

---

## 📖 Quick Navigation

- **[Team Members](#-team-members)** — Meet the 9 agents
- **[Quick Start](#-quick-start)** — Assign your first task in 30 seconds
- **[Directory Guide](#-directory-guide)** — What's in `.squad/`, `.copilot/`, `.github/`
- **[How Squad Works](#-how-squad-works)** — Core concepts and architecture
- **[Working with the Team](#-working-with-the-team)** — Task patterns and best practices
- **[Extending the Team](#-extending-the-team)** — Add skills, create personal squads
- **[Key Files](#-key-files)** — Important files to know
- **[Technology Stack](#-technology-stack)** — Tools and platforms

---

## 🏛️ Team Members

The srebot-team consists of 9 specialized SRE agents (plus Squad the Coordinator). Each agent owns specific SRE domains and works collaboratively on reliability challenges.

| Name | Role | Domain | How to Reach |
|------|------|--------|--------------|
| **Odin** | Lead Architect | Reliability Engineering & SLOs | `squad:odin` |
| **Freya** | Incident Commander | Incident Response & On-Call | `squad:freya` |
| **Thor** | Infrastructure Engineer | Infrastructure Automation & Provisioning | `squad:thor` |
| **Sif** | Observability Engineer | Monitoring, Alerting & Observability | `squad:sif` |
| **Loki** | Automation & CI/CD Engineer | Disaster Recovery & Runbooks | `squad:loki` |
| **Tyr** | Capacity & Reliability Specialist | Capacity Planning & Performance Tuning | `squad:tyr` |
| **Heimdall** | Security & Vulnerability Specialist | Security & Vulnerability Patching | `squad:heimdall` |
| **Idun** | Documentation & Knowledge Keeper | Documentation & Knowledge Management | `squad:idun` |
| **Vidar** | Full-Stack Bridge Engineer | Application-Infrastructure Integration | `squad:vidar` |

### Team Authority & Coordination

- **Odin** coordinates all work and maintains SRE strategy across the team.
- **Freya** leads incident response and escalation.
- **All agents** report decisions, learnings, and blockers to maintain team alignment in `.squad/decisions.md`.
- **Ralph** (monitor) watches the work queue, keeps the team alive between sessions.
- **Scribe** (silent) records decisions, cross-agent context, and session logs.

---

## 🚀 Quick Start

### Assign Work to the Team

**Option 1: Direct Label (Fastest)**

Create a GitHub issue with the work you need. Then add the label `squad:{agent-name}`:

```
1. Go to Issues → New Issue
2. Title: "Design SLO alerts for auth service"
3. Description: Include context, acceptance criteria, blockers
4. Labels: squad:sif (for Observability Engineer)
5. Submit
```

Sif will pick it up in her next session and report progress.

**Option 2: Triage First (Recommended for Complex Work)**

Create an issue and add the `squad` label. Odin (Lead) will triage it, assign it to the right agent, and comment with routing notes:

```
1. Create issue with `squad` label
2. Odin analyzes and adds `squad:{agent-name}` label
3. That agent picks up the work
```

**Option 3: Manual Assignment (RFC or Discussion)**

Create a GitHub Discussion under **Discussions** → **New Discussion** with topic "squad" if you want to propose team direction or get early input before filing a formal issue.

### Check Team Status

- **Team roster & roles:** [.squad/team.md](.squad/team.md)
- **All team decisions:** [.squad/decisions.md](.squad/decisions.md)
- **Each agent's charter & knowledge:** [.squad/agents/{name}/charter.md](.squad/agents/)
- **Work routing rules:** [.squad/routing.md](.squad/routing.md)
- **Team knowledge base:** Check each agent's `history.md` file in `.squad/agents/{name}/history.md`

### Example Scenarios

**Scenario 1: "We need better cloud cost visibility"**
```
Issue: "Implement multi-cloud cost tagging and budgets"
Labels: squad:thor (infrastructure), squad:tyr (capacity planning)
Result: Thor sets up cost allocation, Tyr establishes budgets
```

**Scenario 2: "Our app crashed last night, we need a postmortem"**
```
Issue: "Postmortem for payment service outage on 2026-04-14"
Labels: squad:freya (incident lead)
Result: Freya drives postmortem, coordinates with relevant agents (Sif for observability, Odin for SLO impact)
```

**Scenario 3: "Add database failover testing to our runbooks"**
```
Issue: "Design and document database failover runbook"
Labels: squad:loki (runbooks & automation), squad:idun (documentation)
Result: Loki designs automation, Idun documents the runbook
```

---

## 📂 Directory Guide

### `.squad/` — Team State & Operations

This directory contains all persistent state for the team. GitHub workflows watch this directory to route work and maintain team health.

```
.squad/
├── team.md                 # Roster, roles, project scope, authority
├── routing.md              # How work gets assigned (manual, by domain)
├── decisions.md            # All team decisions (append-only log)
├── decisions/              # Decision details and context (one file per decision)
├── agents/                 # One subdirectory per agent
│   ├── odin/              # Lead Architect
│   │   ├── charter.md     # Role, expertise, responsibilities
│   │   └── history.md     # Learnings, context, completed work
│   ├── freya/             # Incident Commander
│   │   ├── charter.md
│   │   └── history.md
│   ├── thor/
│   ├── sif/
│   ├── loki/
│   ├── tyr/
│   ├── heimdall/
│   ├── idun/
│   ├── vidar/
│   ├── ralph/             # Work queue monitor
│   └── scribe/            # Memory & session logs
├── log/                    # Work session logs
├── orchestration-log/      # Squad coordinator decisions
├── casting/                # Team composition history
├── config.json             # Squad configuration
├── ceremonies.md           # Team rituals & sync patterns
├── identity/               # Team identity metadata
├── plugins/                # Extensible Squad features
└── templates/              # Templates for new agents, decisions
```

**Key files to know:**

- [.squad/team.md](.squad/team.md) — **Start here.** Roster, project scope, SRE pillars, technology stack, team authority.
- [.squad/routing.md](.squad/routing.md) — How to route work to the right agent by domain.
- [.squad/decisions.md](.squad/decisions.md) — Immutable log of all team decisions.
- [.squad/agents/\*\*/charter.md](.squad/agents/) — Agent roles, expertise, responsibilities, working style.
- [.squad/agents/\*\*/history.md](.squad/agents/) — Each agent's learnings, context, and completed tasks.

### `.copilot/` — Skills & Integrations

This directory contains shared knowledge, skills, and MCP (Model Context Protocol) integrations that all team members can access.

```
.copilot/
├── mcp-config.json         # MCP server integrations (tools, APIs, services)
└── skills/                 # Shared domain knowledge files
    ├── kubernetes/
    ├── terraform/
    ├── incident-response/
    ├── observability/
    └── ...
```

**What it does:**
- **Skills** are markdown documents that guide agents on best practices for specific domains (e.g., `kubernetes/` folder contains K8s expertise agents can reference).
- **MCP Configuration** connects the team to external tools and APIs (e.g., cloud CLIs, monitoring platforms, secret services).

**How to extend:**
- Add a new skill file (`.md`) in `.copilot/skills/{domain}/` to share domain expertise with all agents.
- Update `mcp-config.json` to add new tool integrations (requires JSON schema matching the MCP spec).

### `.github/` — Team Governance & Automation

This directory contains GitHub-specific configuration for the team.

```
.github/
├── agents/
│   └── squad.agent.md      # Squad coordinator definition (v0.9.1)
├── workflows/
│   ├── squad-triage.yml      # Triage `squad` label → assigns `squad:{member}`
│   ├── squad-issue-assign.yml # Route labeled issues to team members
│   ├── squad-heartbeat.yml    # Keep team alive, check for stale work
│   └── sync-squad-labels.yml  # Sync roster changes to GitHub labels
```

**What it does:**
- **squad.agent.md** — Defines how Squad (the Coordinator) works, orchestration rules, Init Mode & Team Mode.
- **squad-triage.yml** — When an issue gets `squad` label, Odin triages and assigns `squad:{member}`.
- **squad-issue-assign.yml** — When an issue gets `squad:{member}` label, that agent picks it up.
- **squad-heartbeat.yml** — Periodically checks team health, keeps processes alive.
- **sync-squad-labels.yml** — If team roster changes, updates GitHub labels automatically.

**How to use:**
- All work routing happens automatically via labels—no manual intervention needed.
- If you rename an agent, the sync workflow updates all GitHub labels.

---

## 🛠️ How Squad Works

### Core Concepts

**1. Agents**

Each agent is a persistent AI specialist with:
- A **charter** (role, expertise, responsibilities)
- **History** (learnings, context from previous sessions)
- **Authority** to make decisions within their domain
- Access to team decisions and shared knowledge

Agents are "persistent" — they retain context across sessions. When you assign Sif an observability task, she remembers previous observability decisions, dashboards, and alerting rules you've configured.

**2. Squad (Coordinator)**

Squad orchestrates the team:
- Routes work by analyzing the issue and assigning the right `squad:{member}` label
- Enforces reviewer gates—code or decisions must pass review before merging
- Maintains team health, spawns agents in parallel, maximizes throughput
- Logs all orchestration decisions for transparency

**3. Manual Task Assignment**

The team uses **manual task assignment** (not auto-triage) for deliberate, controlled work:

```
GitHub Issue
    ↓
    Add label `squad:{agent-name}`
    ↓
    Agent picks up in next session
    ↓
    Work completes, issue closes
```

### Workflow Patterns

**Pattern 1: Single-Agent Task**

```
Issue: "Update Prometheus scrape config for new service"
Labels: squad:sif
Timeline: Sif picks up, completes, closes issue
```

**Pattern 2: Multi-Agent Collaboration**

```
Issue: "Design multi-region failover for auth service"
Labels: squad:odin, squad:thor, squad:freya
Timeline: Odin leads (SRE strategy), Thor handles infra, Freya tests on-call flow
```

**Pattern 3: Triage First**

```
Issue (unstarted): "Improve deployment reliability"
Labels: squad (no agent yet)
Odin's action: Triage → Break into smaller issues, assign squad:loki, squad:sif, squad:tyr
Result: Multiple issues ready for assignment
```

**Pattern 4: Escalation**

```
Issue: "Production database replication lag"
Labels: squad:sif (observability)
Sif's discovery: Underlying capacity problem
Sif's action: Comment "capacity issue, escalating to Tyr"
Add label: squad:tyr (capacity planning)
Result: Tyr takes over, plans scaling
```

### Team Decisions

All strategic decisions are recorded in [.squad/decisions.md](.squad/decisions.md). This log is:
- **Append-only** — decisions are never deleted (tracks rationale and reversals)
- **Timestamped** — each decision shows when it was made
- **Linked** — cross-references to GitHub issues, PRs, and agent work
- **Discoverable** — agents consult this log to avoid repeating old debates

Example entry:
```
### 2026-04-15: Adopt Prometheus + Grafana for primary observability (Odin + Sif)
**Issue:** srebot-team/issues/12  
**Decision:** Standard stack is Prometheus for metrics, Grafana for dashboards  
**Rationale:** Multi-cloud visibility, cost-effective, team experience  
**Who decided:** Odin (lead) + Sif (observability expert)  
**Reversible:** Yes (cost and team capacity allow migration)
```

### Knowledge & Context

Each agent has access to:

1. **Their own charter** — Defines their role and expertise
2. **Team.md** — Full roster, project scope, authority structure
3. **Decisions.md** — All team decisions to date
4. **Other agents' history files** — Learnings from previous work
5. **Shared skills** in `.copilot/skills/` — Domain expertise
6. **MCP integrations** — Tools and APIs (cloud CLIs, monitoring platforms, etc.)

Agents use this context to:
- Avoid re-solving the same problems
- Understand team culture and priorities
- Coordinate without requiring a meeting
- Make decisions consistent with established patterns

---

## 💼 Working with the Team

### Task Assignment Patterns

#### Pattern A: Assign to a Specific Agent (Fastest)

You know exactly who should do it:

```bash
# Create the issue in GitHub UI or CLI
gh issue create --title "Design alert escalation rules" \
                 --body "Implement based on SLA we defined" \
                 --label "squad:sif"
```

Sif sees the label, picks it up.

#### Pattern B: Triage First (Recommended for Ambiguous Work)

You're not sure which agent(s) should handle it:

```bash
gh issue create --title "Improve deployment success rate" \
                 --body "Deployments failing ~5% of the time" \
                 --label "squad"
```

Odin triages, adds `squad:{member}` labels, leaves triage notes.

#### Pattern C: Team Effort (Fan-Out)

Work requires multiple agents:

```bash
gh issue create --title "Build cross-region disaster recovery drill" \
                 --label "squad:thor,squad:freya,squad:loki,squad:idun"
```

All four agents pick it up in parallel:
- **Thor** — Infra automation & provisioning
- **Freya** — Incident simulation & response readiness
- **Loki** — Runbook & automation updates
- **Idun** — Document results & lessons

### Example Issues to File

**For Odin (Lead Architect, SLOs & Strategy):**
```
Title: "Define SLOs for the payment data pipeline"
Body: "We need SLI definitions for latency, availability, data freshness"
Labels: squad:odin, squad:sif (observability)
```

**For Freya (Incident Commander):**
```
Title: "Test incident escalation for P0 database failures"
Body: "Schedule a drill for on-call rotation"
Labels: squad:freya
```

**For Thor (Infrastructure Engineer):**
```
Title: "Migrate from StatefulSets to DaemonSets for ingress"
Body: "Current topology causes uneven node load"
Labels: squad:thor
```

**For Sif (Observability Engineer):**
```
Title: "Add RED metrics to order service"
Body: "Need request rate, error rate, duration dashboards"
Labels: squad:sif
```

**For Loki (Automation & CI/CD):**
```
Title: "Build GitHub Actions workflow for cloud cost forecasting"
Body: "Automated cost analysis, alert if trend exceeds 5%"
Labels: squad:loki
```

**For Tyr (Capacity & Reliability):**
```
Title: "Capacity plan for 80% traffic growth"
Body: "Q3 growth expected, need provisioning roadmap"
Labels: squad:tyr
```

**For Heimdall (Security & Vulnerability):**
```
Title: "Zero-trust network policy audit"
Body: "Review all Kubernetes NetworkPolicies, tighten rules"
Labels: squad:heimdall
```

**For Idun (Documentation):**
```
Title: "Write runbook for multi-region failover"
Body: "Document procedures, testing checklist, rollback steps"
Labels: squad:idun
```

**For Vidar (Full-Stack Bridge):**
```
Title: "Design deployment integration for app scaling hints"
Body: "App provides telemetry for optimal auto-scaling"
Labels: squad:vidar
```

### Viewing Agent Knowledge

Each agent's knowledge lives in their charter and history:

```
.squad/agents/sif/charter.md     ← Sif's role, expertise, responsibilities
.squad/agents/sif/history.md     ← Sif's learnings from previous work
```

**To understand an agent's domain:**

1. Read their `charter.md` — Role, expertise, how they work
2. Skim their `history.md` — What have they learned? What issues have they solved?
3. Check [.squad/decisions.md](.squad/decisions.md) — What decisions have they influenced?

**To ask an agent a question:**

Create a GitHub Discussion:
```
Title: "How should we approach multi-cloud observability?"
Category: Squad
Description: We're adding GCP. What's your guidance?
Mention: @sif (if you want a specific agent)
```

### Team Decisions & Communication

**Where decisions live:**
- [.squad/decisions.md](.squad/decisions.md) — The immutable log

**How to propose a decision:**
1. Create a GitHub issue with context and rationale
2. Add label: `squad:odin` (leadership decision) or `squad:{expert}` (expert-led)
3. Agents discuss in comments
4. Once decided, Scribe records in `.squad/decisions.md`

**How to challenge a decision:**
1. Open a GitHub issue or Discussion
2. Reference the decision ID from `.squad/decisions.md`
3. Present new data, constraints, or rationale
4. If convinced, the team updates `.squad/decisions.md` with "Reversed" status and the new decision

---

## 🔧 Extending the Team

### Add a New Skill

Skills are shared knowledge that all agents can reference.

**Step 1:** Create a skill file

```bash
cat > .copilot/skills/terraform/advanced-state.md << 'EOF'
# Terraform State Management

## Best Practices
- Always encrypt state at rest
- Use remote state (S3, GCS, Azure Blob)
- Enable state locking to prevent concurrent writes
- Backup state before major refactors

## When State Gets Corrupted
1. Use `terraform state list` to inspect
2. Isolate the resource: `terraform state rm`
3. Re-import: `terraform import`
EOF
```

**Step 2:** Agents automatically pick it up

Whenever an agent works on Terraform, they can reference this skill. No installation needed.

### Add a New MCP Integration

MCP integrations connect the team to external tools (cloud CLIs, monitoring APIs, secret managers).

**Step 1:** Update `mcp-config.json`

```json
{
  "mcpServers": {
    "datadog-api": {
      "command": "node",
      "args": ["path/to/datadog-mcp-server.js"],
      "env": {
        "DATADOG_API_KEY": "from vault"
      }
    }
  }
}
```

**Step 2:** Agents can now call Datadog APIs

Agents will see Datadog functions available (list dashboards, query metrics, etc.) and can use them in their work.

### Create a Personal Squad for a Subproject

If you have a subproject (e.g., "firewall migration"), create a personal squad:

```bash
mkdir -p .squad.firewall-migration/{agents,log,decisions}
cat > .squad.firewall-migration/team.md << 'EOF'
# Firewall Migration Squad

## Lead
Heimdall (Security) — Design and execution

## Members
- Thor (Infrastructure) — Cloud networking
- Freya (Incidents) — Cutover planning
- Idun (Docs) — Runbooks

## Project Scope
Migrate from legacy firewall to cloud-native security policies
EOF
```

Then route issues to the personal squad:
```
Issue: "VPC security group audit"
Labels: squad.firewall-migration:heimdall
```

(The `.` in the label name separates the squad name from the agent name.)

---

## 📋 Key Files

### Files You Should Know About

| File | Purpose | Who Updates | How Often |
|------|---------|-------------|-----------|
| [.squad/team.md](.squad/team.md) | Roster, roles, project scope | Odin (on team changes) | Rarely |
| [.squad/routing.md](.squad/routing.md) | Work assignment rules | Odin | When new domains emerge |
| [.squad/decisions.md](.squad/decisions.md) | Team decision log | Scribe (agents propose) | Per decision (~weekly) |
| [.squad/agents/*/charter.md](.squad/agents/) | Agent role & expertise | Odin (with agent input) | On role change |
| [.squad/agents/*/history.md](.squad/agents/) | Agent learnings & context | Each agent | After significant work |
| [.copilot/mcp-config.json](.copilot/mcp-config.json) | Tool integrations | DevOps leads | When adding tools |
| [.github/agents/squad.agent.md](.github/agents/squad.agent.md) | Squad coordinator logic | Admins only | On Squad version updates |
| [.github/workflows/*.yml](.github/workflows/) | Automation & routing | Admins only | On workflow improvements |

### Files You Might Edit

**Add a team member's context:**
```bash
vi .squad/agents/odin/history.md
# Append your learnings, discoveries, gotchas, patterns
```

**Propose a team decision:**
```bash
# Create GitHub issue with context
# Odin & Scribe will record decision in:
vi .squad/decisions.md
```

**Share a skill with the team:**
```bash
vi .copilot/skills/kubernetes/deployment-patterns.md
# Add best practices, examples, gotchas
```

---

## 🔗 Technology Stack

### Container Orchestration
- **Kubernetes** (EKS on AWS, AKS on Azure, GKE on GCP)
- Multi-cluster management across three clouds
- Workload isolation via namespaces
- Service mesh considerations (Istio, Linkerd)

### Infrastructure as Code
- **Terraform** — Primary IaC tool for multi-cloud provisioning
- **CloudFormation** — AWS-native templates where needed
- Module library for reusable infrastructure patterns
- State management in remote backends (S3, GCS, Azure Blob)

### Containerization
- **Docker** — Container builds and registries
- Scanning and vulnerability management
- Multi-stage builds for optimization

### CI/CD Pipelines
- **GitHub Actions** — Primary CI/CD (this repo)
- **Azure DevOps Pipelines** — For teams on Azure-first
- Deployment automation, artifact management, testing gates

### Cloud Platforms
- **AWS** (EKS, RDS, Lambda, S3, networking)
- **Azure** (AKS, Cosmos DB, Functions, networking)
- **GCP** (GKE, Cloud SQL, Pub/Sub, networking)
- Multi-cloud strategy for resilience & vendor independence

### Observability Stack
- **Prometheus** — Metrics collection
- **Grafana** — Dashboards and visualization
- **Datadog** or **New Relic** — Optional APM/observability platform
- **Distributed Tracing** — For service-to-service visibility
- **Log Aggregation** — ELK, Loki, or cloud-native logging

### Security & Compliance
- Secrets management (HashiCorp Vault, AWS Secrets Manager, etc.)
- Vulnerability scanning in CI/CD
- Patch management and supply-chain security
- Network policies and zero-trust architecture

---

## 🎯 Next Steps

### 1. Read Team Context (5 min)
- [ ] Read [.squad/team.md](.squad/team.md) for roster and project scope
- [ ] Skim [.squad/routing.md](.squad/routing.md) to understand how work gets assigned

### 2. Meet the Team (10 min)
- [ ] Read charters for the 2-3 agents most relevant to your work:
  - Lead Architect: [Odin's charter](.squad/agents/odin/charter.md)
  - Incident Management: [Freya's charter](.squad/agents/freya/charter.md)
  - Infrastructure: [Thor's charter](.squad/agents/thor/charter.md)
  - Observability: [Sif's charter](.squad/agents/sif/charter.md)

### 3. Assign Your First Task (2 min)
Create a GitHub issue and add the label `squad:{agent-name}`:

**Example:**
```
Title: "Design alert routing for critical SLO violations"
Body: "Team needs clear escalation paths for P0 incidents"
Labels: squad:sif (Observability) or squad:freya (Incident Commander)
```

### 4. Check Team Decisions (Ongoing)
When you're curious about how the team approaches something, consult [.squad/decisions.md](.squad/decisions.md). It's the source of truth.

### 5. Share Knowledge (Optional)
If you discover something useful, add a skill to [.copilot/skills/](.copilot/skills/):

```bash
mkdir -p .copilot/skills/incident-response
echo "# De-escalation Patterns

When an incident is not actually critical..." > .copilot/skills/incident-response/false-alarms.md
```

---

## 🤝 Contributing

This repository is the operational hub for the team. Direct contributions:

- **Issues & tasks:** Create a GitHub issue with context. Label it `squad:{agent-name}`.
- **Team decisions:** Propose in an issue or Discussion. Odin reviews and records in `.squad/decisions.md`.
- **Skills & knowledge:** Add to `.copilot/skills/{domain}/` to share with the team.
- **Agent feedback:** Open a Discussion or comment on issues where an agent works.

All work is tracked in GitHub issues and `.squad/` state files. The team's decisions, learnings, and work history are all recorded here for transparency and continuity.

---

## 📞 Help & Support

**Questions about:**

- **How to assign work?** → See [Quick Start](#-quick-start)
- **Agent expertise or availability?** → Check their charter in [.squad/agents/](.squad/agents/)
- **Past team decisions?** → See [.squad/decisions.md](.squad/decisions.md)
- **What agents are working on?** → Check their `history.md` files
- **How to propose a new skill?** → Add to [.copilot/skills/](.copilot/skills/) directory

For questions, create a GitHub Discussion with label `squad` and the team will respond.

---

**Last updated:** 2026-04-15  
**Team coordinator:** Squad v0.9.1  
**Created by:** sddev12
