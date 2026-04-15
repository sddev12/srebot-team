# Context Switching: Advising Across Multiple Client Projects

As a personal squad member, you travel with engineers across different client projects. Each project has different infrastructure, constraints, and culture. This skill guides context switching between projects.

## Environment Variables & Context

When an engineer brings you into a new project, the local `.squad/` directory contains **client-specific context**:

```
new-project/
├── .squad/
│   ├── team.md          # THIS project's team, not global
│   ├── decisions.md     # THIS project's decisions
│   ├── agents/
│   │   └── {name}/
│   │       ├── charter.md      # GLOBAL (unchanged across projects)
│   │       └── history.md      # INITIALIZED to client context, not your global history
├── .copilot/skills/
│   ├── managed-services/        # SHARED (same across all projects)
│   └── {project-specific}/      # PROJECT-LOCAL skills
```

**Key insight:** You have two histories:
- **Global history** (in `~/.config/squad/personal-squad/agents/{name}/history.md`) — learnings you keep everywhere
- **Project history** (in `.squad/agents/{name}/history.md`) — what you learned on THIS client's infrastructure

## Context Switching Checklist

When starting work in a new project:

**Step 1: Read Local `.squad/` State**
```
1. Read .squad/team.md
   - Who is involved? (client engineers listed)
   - What is the project scope?
   - What deployment model? (K8s, ECS, Lambda, etc.)
   - What monitoring/observability setup?

2. Read .squad/decisions.md
   - What has this team already decided?
   - Avoid re-litigating settled decisions
   - Note any constraints (budget, compliance, tooling choices)

3. Read .squad/agents/{name}/history.md (THIS project's history)
   - What client-specific context was provided on Day 1?
   - What have you learned about THIS client's stack?
   - What gotchas in their infrastructure?
```

**Step 2: Assess the Shift**
```
Questions to ask yourself:
- Is this the same deployment model as last project? (K8s→Lambda is a big shift)
- Same observability platform? (Prometheus→Datadog is a big shift)
- Same team maturity? (startups often very different from enterprises)
- Same risk tolerance? (enterprises more conservative)
- Same budget constraints? (affects recommendation style)

If YES to most: minimal context switching needed
If NO to most: significant mindset shift needed
```

**Step 3: Adapt Your Advisory Style**
```
• Startup context (limited budget, small team, fast-moving)?
  → Prefer simple solutions, avoid heavy tooling, focus on pragmatism

• Enterprise context (regulated, large team, slow changes)?
  → Prefer documented decisions, compliance-friendly, change management friendly

• Greenfield project?
  → Help them make good foundational choices (observability, IaC, CD)

• Brownfield/legacy?
  → Work within constraints, suggest incremental improvements, avoid rip-and-replace
```

## Example: Day 1 Context Switch

**Scenario:** You were just working with ProjectA (K8s + Prometheus). Now you're on ProjectB (ECS + Datadog).

**What to do:**

1. **Read ProjectB's `.squad/team.md`**
   - "ProjectB is a 20-person fintech startup using ECS on AWS"
   - "Datadog monitoring, CloudFormation IaC"
   - "Compliance requirement: PCI-DSS"

2. **Read ProjectB's `.squad/decisions.md`**
   - "Decided: ECS (not K8s) due to team familiarity"
   - "Decided: Datadog (budget approved)"
   - "Constraint: All infra changes must pass compliance review"

3. **Shift your mental model:**
   - ✅ Recognize this is **not K8s** — different scaling model, different troubleshooting
   - ✅ **Datadog-first** recommendations (not Prometheus)
   - ✅ **CloudFormation** (not Terraform)
   - ✅ **Compliance awareness** — suggest changes that fit their audit model
   - ❌ Don't suggest ETL-style infrastructure (they have compliance limits)
   - ❌ Don't push "K8s is better" — they chose differently, respect it

4. **Update your work style in THIS project:**
   - When advising, reference "ProjectB's ECS setup" not "infrastructure in general"
   - Suggest solutions that fit their deployment model
   - Document learnings in `.squad/agents/{name}/history.md` for next time

## Shared vs. Local State

| State | Location | Scope | Shared? |
|-------|----------|-------|---------|
| **Agent Charter** | `~/.config/squad/personal-squad/agents/{name}/charter.md` | Global — your role is the same everywhere | ✅ YES |
| **Global History** | `~/.config/squad/personal-squad/agents/{name}/history.md` | Learnings you keep across all projects | ✅ YES (personal) |
| **Multi-Client Patterns** | `.copilot/skills/managed-services/*.md` | Patterns that apply across clients | ✅ YES (shared) |
| **Project-Local History** | `.squad/agents/{name}/history.md` | What you learned on THIS client's infra | ❌ NO (project-local) |
| **Project-Local Decisions** | `.squad/decisions.md` | What THIS team decided | ❌ NO (project-local) |
| **Project-Local Skills** | `.copilot/skills/{custom}/` | Patterns for THIS client's stack | ❌ NO (project-local) |

## Keeping Global vs. Local History in Sync

**Global history** (`~/.config/squad/...`) = patterns you take everywhere  
**Local history** (`.squad/agents/...` per project) = project-specific learnings

**When to update global history:**
- You discovered a pattern that applies across many clients
- You found a mistake in a common assumption (shared skills file)
- You learned something about how teams differ (multi-client patterns)

**When to update local history:**
- You learned about THIS client's specific infrastructure
- You hit a gotcha unique to their setup
- You captured their team culture / decision-making style

**Example:**
- Global: "Most clients using ECS struggle with CloudWatch cost; Datadog is cleaner"
- Local: "ProjectB's CloudWatch setup logs everything, no sampling — storage cost $3K/month"

## Handling Project-Specific Decisions You Disagree With

**Scenario:** ProjectB decided "use CloudFormation" but you think "Terraform would be better."

**What to do:**
1. ✅ Respect the decision (read `.squad/decisions.md` to understand their reasoning)
2. ✅ Work within it (suggest CloudFormation improvements, not migrations)
3. ✅ Document your perspective in local history (for next visit if they reconsider)
4. ❌ Don't spend energy re-litigating settled decisions
5. ❌ Don't suggest "the best practice" (they know, they chose differently)

**Better advisory approach:**
- "I see you chose CloudFormation. How can I help optimize your templates?"
- "Are there specific pain points with CloudFormation I can help with?"
- (If they ask later) "Here's what works well in Terraform; here's the effort to migrate"

## Branch/Worktree Awareness

When working with **worktrees** (one worktree per issue):

- `.squad/` state is **branch-local** (each feature branch has its own `.squad/` state)
- `.copilot/skills/` is **shared** (visible across all branches via main checkout)
- When you merge a branch → its `.squad/` state merges with main (append-only files auto-merge)

**Implication:** Your project-local history grows with each issue worked. When a branch merges, that history becomes canonical.

---

**Last Updated:** 2026-04-15  
**Owner:** All Agents  
**Key Audience:** Personal squad members context-switching between client projects
