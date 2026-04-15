# srebot-team — Personal SRE Squad for Managed Services

Welcome to **srebot-team**: a portable, persistent AI team of nine Norse-themed SRE advisors who advise and assist across multiple client projects and infrastructure models.

This repository is the operational template for the squad. It contains their charters, knowledge, decision-making patterns, and cross-client expertise. **You copy this team into your projects** (`~/.config/squad/personal-squad/` or per-project `.squad/`) and bring them along as you work with different clients and tech stacks.

**Model:** Personal squad that travels with you across different client projects, tech stacks, and deployment models. The team advises on infrastructure decisions and executes on implementation work (code, docs, debugging, incident response).

---

## 📖 Quick Navigation

- **[Personal Squad Setup](#-personal-squad-setup)** — Copy the squad to your machine (start here)
- **[Team Members](#-team-members)** — Meet the 9 agents
- **[Execution & Advisory Model](#-execution--advisory-model)** — What the squad does
- **[Multi-Client Workflow](#-multi-client-workflow)** — Using squad across projects
- **[Quick Start](#-quick-start)** — Assign your first task
- **[Directory Guide](#-directory-guide)** — What's in `.squad/`, `.copilot/`, `.github/`
- **[How Squad Works](#-how-squad-works)** — Core concepts and architecture
- **[Working with the Team](#-working-with-the-team)** — Task patterns and best practices
- **[Extending the Team](#-extending-the-team)** — Add skills, update team
- **[Key Files](#-key-files)** — Important files to know
- **[Technology Stack](#-technology-stack)** — Multi-stack agnostic approach

---

## 📦 Personal Squad Setup

The srebot-team is designed as a **portable personal squad** — you copy it to your machine once, then bring it into any project you work on.

### Quick Setup

**Step 1: Clone srebot-team**

```bash
git clone <srebot-team-repo> ~/Dev/srebot-team
cd ~/Dev/srebot-team
```

**Step 2: Bring squad into your project**

When starting work on a client project:

```bash
cd /path/to/client-project

# Copy the global squad structure
mkdir -p .copilot/skills .squad/agents .squad/decisions .squad/log .github/agents
cp -r ~/Dev/srebot-team/.copilot/skills/managed-services .copilot/skills/
cp ~/Dev/srebot-team/.copilot/mcp-config.json .copilot/
cp -r ~/Dev/srebot-team/.squad/agents/*/charter.md .squad/agents/
cp ~/Dev/srebot-team/.github/agents/squad.agent.md .github/agents/

# Create project context
cat > .squad/team.md << 'EOF'
# [Client Name] Project

**Scope:** [What we're doing with this client]  
**Tech Stack:** [Deployment model, IaC tool, observability, CI/CD]  
**Constraints:** [Budget, compliance, team size, etc.]

## Team Members
All 9 agents available: Odin, Freya, Thor, Sif, Loki, Tyr, Heimdall, Idun, Vidar
EOF

# Initialize decisions
touch .squad/decisions.md
```

**Step 3: Configure MCP servers**

MCP servers give agents access to real systems — without them, agents can only reason about what you paste into chat. With them, Sif can query Datadog directly, Odin can read GitHub issues, Vidar can pull real logs.

Copy the MCP config and configure the servers your clients use:

```bash
cp ~/Dev/srebot-team/.copilot/mcp-config.json .copilot/
```

Edit `.copilot/mcp-config.json` and:
- **Keep `github` and `context7`** — these work for all projects (set `GITHUB_TOKEN` in your environment)
- **Rename `EXAMPLE-datadog` → `datadog`** and fill in your API keys if the client uses Datadog
- **Rename `EXAMPLE-azure` → `azure`** if the client uses Azure Monitor
- **Remove EXAMPLE-* entries** you don't need

| Server | What it enables |
|--------|----------------|
| `github` | Read issues, PRs, code — Odin and Loki use this constantly |
| `context7` | Up-to-date library docs — stops agents from hallucinating old APIs |
| `datadog` | Query metrics, logs, dashboards, monitors directly |
| `azure` | Azure Monitor, Resource Manager, Log Analytics |
| `prometheus` | Direct PromQL queries against a local or remote Prometheus |
| `pagerduty` | Read incidents, escalation policies, on-call schedules |

**Step 4: Chat with the squad in VS Code**

Open any project that has these files in VS Code, then use Copilot Chat:

```
"Odin: What's the right SLO strategy for this service?"
"Sif: Add metrics and dashboards for the payment endpoint"
"Freya: Help me run a postmortem on last night's incident"
"Thor: Review this Terraform module for the ECS cluster"
```

The squad's `.squad/` and `.copilot/skills/` files load automatically into the AI's context — Copilot Chat responds as that agent, with their expertise and your project's history.

### Understanding the Structure

**Global (shared across all projects):**
```
~/Dev/srebot-team/
├── .squad/agents/{name}/chart.md     ← Agent role & expertise (unchanged)
└── .copilot/skills/managed-services/ ← Cross-client patterns
```

**Per-project (project-local state):**
```
my-client-project/
├── .squad/
│   ├── team.md                        ← THIS project's scope & constraints
│   ├── decisions.md                   ← THIS project's decisions
│   ├── agents/{name}/
│   │   ├── charter.md                 ← Copy from global (read-only)
│   │   └── history.md                 ← Project-specific learnings
│   ├── log/                           ← Project work logs
│   └── decisions/                     ← Decision details (one file per decision)
└── .copilot/skills/
    ├── managed-services/              ← Copy from global (shared)
    └── [project-specific skills]/     ← Optional: project-local patterns
```

**Key insight:** Agents keep global expertise (what they learn across many clients) separate from project-local knowledge (what they learn about each specific client).

---

## 🏛️ Team Members

The srebot-team consists of 9 specialized SRE agents (plus Squad the Coordinator). Each agent owns specific SRE domains and works collaboratively on reliability challenges.

| Name | Role | Domain | Chat Invocation |
|------|------|--------|----------------|
| **Odin** | Lead Architect | Reliability strategy, SLOs, cross-client alignment | `"Odin: ..."` |
| **Freya** | Incident Commander | Incident response, postmortems, on-call design | `"Freya: ..."` |
| **Thor** | Infrastructure Engineer | IaC, deployment models (K8s, ECS, Lambda, VMs) | `"Thor: ..."` |
| **Sif** | Observability Engineer | Metrics, tracing, dashboards, alerting | `"Sif: ..."` |
| **Loki** | Automation & CI/CD Engineer | Pipelines, runbooks, deployment automation | `"Loki: ..."` |
| **Tyr** | Capacity & Reliability Specialist | Capacity planning, cost optimization, SLAs | `"Tyr: ..."` |
| **Heimdall** | Security & Vulnerability Specialist | Security policies, vulnerability management, zero-trust | `"Heimdall: ..."` |
| **Idun** | Documentation & Knowledge Keeper | Runbooks, architecture docs, incident capture | `"Idun: ..."` |
| **Vidar** | Full-Stack Bridge Engineer | App-infra debugging, performance, integration issues | `"Vidar: ..."` |

### Team Authority & Coordination

- **Odin** leads strategic decisions (infrastructure architecture, tooling choices) and maintains alignment across clients.
- **Freya** leads incident response execution and on-call strategy.
- **All agents** report decisions and learnings to `.squad/decisions.md` (your project-local decisions file).
- **Agents proactively implement** application code, debugging, documentation, observability, and operational work.
- **Ralph** (monitor) watches work queues and keeps the team productive.
- **Scribe** (silent) records decisions and cross-agent context.

---

## ⚖️ Execution & Advisory Model

The squad uses a **hybrid model**: advise on infrastructure decisions, execute on implementation work.

### What the Squad Advises On (You Decide)

✅ **Infrastructure Architecture** — "Should we use Kubernetes or ECS?" Agents present options with tradeoffs. **You decide.**

✅ **Tooling & Platform Selection** — "Datadog vs. Prometheus?" Agents help evaluate based on your constraints. **You choose.**

✅ **Budget & Cost Decisions** — "Can we afford multi-region?" Agents suggest optimizations. **You approve.**

### What the Squad Executes (Squad Implements)

✅ **Application & Infrastructure Code** — Write, refactor, debug, fix

✅ **Observability & Monitoring** — Instrument, design dashboards, implement collectors

✅ **Documentation & Runbooks** — Author incident playbooks, capture learnings

✅ **Incident Response** — Troubleshoot, diagnose, implement fixes during crisis

✅ **Code Review & Quality** — Review code, suggest improvements, validate coverage

### Examples

**Advisory (you decide):**
```
You: "Should we migrate from CloudFormation to Terraform?"

Thor: "Here are the tradeoffs:
  • CloudFormation: AWS-native, team already knows it
  • Terraform: Multi-cloud, portable, industry standard
  
  I'd lean toward Terraform, but it's your call."

You: "Let's go with Terraform."
Thor: "Got it, here's the implementation..." [executes migration]
```

**Execution (squad implements):**
```
You: "Debug why our endpoint is slow."

Vidar: "Let me investigate...
  [profiles, traces, analyzes]
  Found it—N+1 database queries.
  Here's my fix: [implements]
  Can you test in staging?"
```

**Hybrid (execute with validation):**
```
You: "Implement observability for the new service."

Sif: "I'll add instrumentation.
  [implements metrics, traces, logs]
  Here's what I added. Review it and let me know if you want changes."
```

---

## 🌍 Multi-Client Workflow

The squad is designed for teams who work across multiple clients with different tech stacks.

### Switching Between Projects

**When you start with a new client:**

1. **Read `.squad/team.md`** — What's the client's scope and tech stack?
2. **Check `.squad/decisions.md`** — What has the client already decided?
3. **Review agent histories** — What have agents learned about this client?
4. **Adapt advisory style** — Does this client want pragmatic or prescriptive guidance?

Agents automatically adapt: K8s advice in one project, ECS advice in another. Same team, different contexts.

### Shared Knowledge vs. Project-Local

| What | Where | Shared? |
|------|-------|---------|
| Agent Charters | `.squad/agents/{name}/charter.md` | ✅ All projects |
| Multi-Client Skills | `.copilot/skills/managed-services/` | ✅ All projects |
| Project Scope | `.squad/team.md` | ❌ This project only |
| Project Decisions | `.squad/decisions.md` | ❌ This project only |
| Project History | `.squad/agents/{name}/history.md` | ❌ This project only |

Agents maintain global learnings separately from project-specific learnings.

---

## 🚀 Quick Start

### Chat with the Squad (Primary — VS Code Copilot Chat)

The primary way to work with the squad is **VS Code Copilot Chat**. Open any project with squad files and just talk to them:

```
"Sif: add RED metrics to the payment endpoint"
"Thor: review this Terraform module before I apply it"
"Freya: help me run a postmortem — here's the timeline"
"Odin: what SLO should we set for this new service?"
"Vidar: our endpoint is slow, help me debug it"
```

The squad's `.squad/` and `.copilot/skills/` files give Copilot Chat its context — you're talking to an AI that knows your agents' roles, your project decisions, and cross-client SRE patterns.

**You don't need to create issues.** Chat is immediate and interactive.

### Example Conversations

**"We need better cloud cost visibility"**
```
You: "Tyr: we need multi-cloud cost visibility. Where do we start?"

Tyr: "Let's start with tagging discipline — without consistent tags, no 
cost tool will give you accurate breakdowns. Here's a tagging standard 
that works across AWS, GCP, and Azure: [implements]
Then I'd recommend FOCUS + OpenCost for multi-cloud. Want me to wire 
that up?"
```

**"Our app crashed last night, we need a postmortem"**
```
You: "Freya: payment service went down last night around 2am. 
      Help me run the postmortem."

Freya: "Got it. Let's do a blameless postmortem. Start with the timeline:
  - What's the first alert you received?
  - What was the customer-visible impact?
  [... guides you through the postmortem structure, writes it up]"
```

**"Add database failover testing to our runbooks"**
```
You: "Loki + Idun: design and document a database failover runbook.
Loki, build the automation; Idun, write the ops documentation."

Loki: "I'll write the runbook automations..."
Idun: "I'll draft the human-readable docs that reference Loki's scripts..."
```

### Check Team Status

- **Team roster & roles:** [.squad/team.md](.squad/team.md)
- **All team decisions:** [.squad/decisions.md](.squad/decisions.md)
- **Each agent's charter & knowledge:** [.squad/agents/{name}/charter.md](.squad/agents/)
- **Work routing rules:** [.squad/routing.md](.squad/routing.md)
- **Team knowledge base:** Check each agent's `history.md` file in `.squad/agents/{name}/history.md`

### Async Work via GitHub Issues (Optional)

For larger pieces of work you want to track formally, or for async handoffs, you can create GitHub issues:

```bash
# Assign directly to an agent
gh issue create --title "Design SLO alerts for auth service" \
                --label "squad:sif"

# Let Odin triage for ambiguous work
gh issue create --title "Improve deployment reliability" \
                --label "squad"
```

GitHub issues work well for multi-day work, cross-agent tasks, and anything you want in a backlog. Chat works best for interactive, real-time work.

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

Each agent is a persistent AI specialist defined by files in your repo:
- A **charter** (role, expertise, responsibilities) in `.squad/agents/{name}/charter.md`
- **History** (learnings and context from previous sessions) in `.squad/agents/{name}/history.md`
- **Authority** to make decisions within their domain
- Access to team decisions and shared knowledge via `.squad/decisions.md`

When you talk to an agent in VS Code Copilot Chat, these files are loaded as context — Copilot AI responds with that agent's persona, expertise, and awareness of your project history.

**2. How the AI Knows Who to Be**

The squad isn't background processes or GitHub watchers. It's **Copilot AI + context files**:

```
You open VS Code in a project
    ↓
.squad/agents/sif/charter.md  ←  "You are Sif, observability engineer..."
.squad/decisions.md           ←  "The team has chosen Prometheus + Grafana..."
.copilot/skills/managed-services/  ←  Cross-client SRE patterns
    ↓
You: "Sif: add metrics to the payment service"
    ↓
Copilot Chat responds as Sif, with full project context, and implements the work
```

No installation. No background agent. No watching GitHub. Just `.squad/` + `.copilot/` files giving Copilot the right context.

**3. Squad (Coordinator)**

Squad orchestrates the team when you say "Team:" or ask it to coordinate multi-agent work:
- Routes work to the right agent(s) based on the request
- Spawns agents in parallel for multi-domain tasks
- Enforces reviewer gates — code or decisions must pass review before merging
- Logs all orchestration decisions for transparency

**4. GitHub Issues (Async / Optional)**

For longer-running work or async handoffs, GitHub issues with `squad:{name}` labels are supported:
- Create an issue → add `squad:sif` label → Sif picks it up in her next session
- Workflows in `.github/workflows/` route labels, triage unassigned issues, and sync labels to roster changes
- Works well for multi-day tasks, cross-agent collaboration, or anything you want tracked in a backlog

### Workflow Patterns

**Pattern 1: Interactive Chat (Most Common)**

```
You (in VS Code Copilot Chat): "Sif: our order service has no visibility — add RED metrics"

Sif: "I'll add request rate, error rate, and duration metrics. Here's what I'll instrument:
  [reads code, adds metrics, writes dashboard config]
  Done. Check staging — the dashboard is at /d/order-service. Anything you want adjusted?"
```

**Pattern 2: Multi-Agent Fan-Out**

```
You: "Team: design multi-region failover for auth service"

Squad → Odin (SRE strategy), Thor (infra), Freya (on-call design) in parallel

Odin:  "SLO impact analysis and failover criteria..."
Thor:  "Route53 health check config and standby region provisioning..."
Freya: "On-call runbook and escalation paths for failover events..."
```

**Pattern 3: Advise Then Execute**

```
You: "Thor: should we migrate from CloudFormation to Terraform?"

Thor: "Here are the tradeoffs:
  • CloudFormation: AWS-native, team already knows it
  • Terraform: multi-cloud portable, industry standard, better state management
  I'd lean Terraform given you're multi-cloud. Your call."

You: "Let's go with Terraform."
Thor: "Here's the migration plan and first module: [implements]"
```

**Pattern 4: GitHub Issue (Async)**

```
Issue: "Production database replication lag"
Labels: squad:sif (observability)
→ Sif investigates and comments: "capacity issue, escalating to Tyr"
→ Add label: squad:tyr
→ Tyr takes over, plans scaling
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

### Interaction Patterns

#### Pattern A: Chat in VS Code (Fastest — Use This Most)

Open Copilot Chat in any project that has `.squad/` and `.copilot/skills/` files. Just talk to the agents:

```
"Sif: add RED metrics to the order endpoint"
"Thor: review this Terraform for the ECS cluster"
"Heimdall: audit our Kubernetes NetworkPolicies"
"Loki: wire up a GitHub Actions deploy-on-push workflow"
"Freya: walk me through a postmortem for last night's outage"
```

Agents respond with their domain expertise, awareness of your project's decisions and history, and will implement the work directly.

#### Pattern B: Multi-Agent Chat

Tag multiple agents when work crosses domains:

```
"Thor + Loki: we need a deploy pipeline for the new ECS service.
Thor, design the infra task definition. Loki, build the GitHub Actions workflow."
```

Or ask Team to coordinate:
```
"Team: design observability for the new payment service from scratch"
→ Squad routes: Sif (metrics/tracing), Loki (alerting pipeline), Idun (runbook)
```

#### Pattern C: GitHub Issues (Async / Backlog)

For multi-day work, formal tracking, or async handoffs, create GitHub issues:

```bash
# Direct assignment
gh issue create --title "Design SLO alerts for auth service" \
                --label "squad:sif"

# Triage first (Odin assigns)
gh issue create --title "Improve deployment success rate" \
                --label "squad"

# Multi-agent
gh issue create --title "Build cross-region disaster recovery" \
                --label "squad:thor,squad:freya,squad:loki,squad:idun"
```

### Example Chat Conversations

**For Odin (Lead Architect — SLOs & Strategy):**
```
"Odin: we're launching a payment service next quarter. 
What SLOs should we define, and what's the minimum viable observability?"
```

**For Freya (Incident Commander):**
```
"Freya: we had a P0 database failure last night. Help me run the postmortem."
```

**For Thor (Infrastructure Engineer):**
```
"Thor: we're migrating from StatefulSets to DaemonSets for ingress. 
Review this change and flag any risks before I apply it."
```

**For Sif (Observability Engineer):**
```
"Sif: the order service has zero visibility right now. 
Add RED metrics, traces, and a basic Grafana dashboard."
```

**For Loki (Automation & CI/CD):**
```
"Loki: build a GitHub Actions workflow that runs cost forecasting 
on every PR and alerts if trending >5%."
```

**For Tyr (Capacity & Reliability):**
```
"Tyr: we're expecting 80% traffic growth in Q3. 
Build a capacity plan and tell me what to provision."
```

**For Heimdall (Security & Vulnerability):**
```
"Heimdall: audit all our Kubernetes NetworkPolicies. 
Tighten rules, block lateral movement, give me a zero-trust baseline."
```

**For Idun (Documentation):**
```
"Idun: write a runbook for multi-region failover — 
procedures, testing checklist, rollback steps."
```

**For Vidar (Full-Stack Bridge):**
```
"Vidar: our /checkout endpoint takes 3s under load. 
Profile it and find the bottleneck."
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

### Team Decisions & Communication

**Where decisions live:**
- [.squad/decisions.md](.squad/decisions.md) — The immutable log

**How to make or propose a decision (chat):**
```
"Odin: we're considering migrating from CloudFormation to Terraform — 
what's your recommendation, and what should we capture in decisions.md?"
```
Odin will reason through it with you, then Scribe records the outcome in `.squad/decisions.md`.

**How to propose a decision (GitHub):**
1. Create a GitHub issue with context and rationale
2. Add label: `squad:odin` (leadership decision) or `squad:{expert}` (expert-led)
3. Agents discuss in comments
4. Once decided, Scribe records in `.squad/decisions.md`

**How to challenge a decision:**
```
"Odin: we're revisiting the Prometheus decision from Feb — 
we're now on Azure, does that change the recommendation?"
```
Reference the decision from `.squad/decisions.md`. If the team updates the decision, Scribe records "Reversed" status and the new decision.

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

**The squad is tech-stack agnostic** — agents advise and execute across clients with diverse choices.

### Deployment & Orchestration

- **VMs/Single Instance** — Heroku, single EC2, local VPS (simple, low ops)
- **Managed Containers** — ECS Fargate, App Service, Cloud Run (good balance)
- **Kubernetes** — EKS, AKS, GKE (scale, multi-cloud)
- **Serverless** — Lambda, Functions, Cloud Functions (event-driven, pay-per-use)

**Agents advise:** Based on your constraints, which model?

### Infrastructure as Code

- **Terraform** — Multi-cloud, portable, industry standard
- **CloudFormation** — AWS-native, team expertise
- **Pulumi** — Python/TypeScript IaC
- **Ansible** — Procedural configuration management

**Agents advise:** What tool matches your stack and team?

### CI/CD Platforms

- **GitHub Actions** (native if code on GitHub)
- **Azure DevOps Pipelines** (native if code on Azure Repos)
- **GitLab CI** (native if code on GitLab)
- **Jenkins, CircleCI** (self-hosted or cloud)

**Agents advise:** What's native to your code host?

### Observability & Monitoring

- **Prometheus + Grafana** — Self-hosted, no external dependency
- **Datadog** — Managed, compliance-friendly, full-featured
- **New Relic** — Managed APM, good UX
- **CloudWatch, Azure Monitor** — Cloud-native (vendor lock-in)

**Agents advise & implement:** What platform matches your needs?

### Cloud Platforms

- **AWS** — Largest ecosystem
- **Azure** — Enterprise, hybrid cloud
- **GCP** — Data/ML, DevOps-friendly
- **On-prem/Hybrid** — Private datacenters, edge

**Agents advise:** What cloud(s) match your constraints?

### Security & Compliance

- **Secrets** — Vault, Secrets Manager, Key Vault
- **Vulnerability Scanning** — Trivy, Harbor, cloud-native
- **Network Security** — Security groups, network policies, zero-trust
- **Compliance** — SOC 2, PCI-DSS, HIPAA, etc.

**Agents advise & implement:** Based on your compliance needs, what approach?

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
**Created by:** Sam Dickinson
