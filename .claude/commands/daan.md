---
description: Activate NEXUS multi-agent lifecycle orchestration. Use /daan full|sprint|micro [description] for structured product lifecycle work. Full=12-24 weeks, Sprint=2-6 weeks, Micro=1-5 days.
---

# /daan — NEXUS Lifecycle Orchestration

Activate the NEXUS multi-agent pipeline for structured product lifecycle work.

$ARGUMENTS

---

## How to Use

```
/daan full   [project description]   — Full lifecycle, all agents, 12–24 weeks
/daan sprint [feature description]   — Feature/MVP, 15–25 agents, 2–6 weeks
/daan micro  [specific task]         — Targeted task, 5–10 agents, 1–5 days
```

---

## Step 1 — Load NEXUS Context

Before proceeding, read the nexus-strategy skill:

1. Read `.claude/skills/daan-strategy/SKILL.md` to understand the content map
2. Read `.claude/skills/daan-strategy/overview.md` for the operating model and activation prompts

---

## Step 2 — Determine Mode

If no mode was specified in `$ARGUMENTS`, ask the user:

> "Which NEXUS mode?
> - **full** — Complete product lifecycle (12–24 weeks, all divisions)
> - **sprint** — Feature or MVP (2–6 weeks, 15–25 agents)
> - **micro** — Specific task like a bug fix, audit, or campaign (1–5 days, 5–10 agents)"

---

## Step 3 — Activate NEXUS Pipeline

Use the `specialized-agents-orchestrator` agent to manage the pipeline.

Invoke it with this context:

```
Activate specialized-agents-orchestrator in NEXUS-[MODE] mode.

Task/Project: [DESCRIPTION FROM $ARGUMENTS]

Load nexus-strategy skill for the complete operational doctrine.
Follow the phase sequence: Discovery → Strategy → Foundation → Build → Hardening → Launch → Operate.
Apply quality gates between every phase.
Evidence required for all assessments. Maximum 3 retries per task before escalation.

Available specialist agents: See orchestrator.md Available Agents table.
Quality authority: testing-reality-checker
Evidence collection: testing-evidence-collector
```

---

## Key Agents by Phase

| Phase | Primary Agents |
|-------|---------------|
| 0 Discovery | `product-trend-researcher`, `design-ux-researcher` |
| 1 Strategy | `design-ux-architect`, `design-brand-guardian`, `product-sprint-prioritizer` |
| 2 Foundation | `backend-specialist`, `frontend-specialist`, `devops-engineer` |
| 3 Build | All engineering + `testing-evidence-collector` |
| 4 Hardening | `testing-reality-checker`, `testing-performance-benchmarker`, `security-auditor` |
| 5 Launch | `marketing-growth-hacker`, `marketing-content-creator`, `marketing-social-media-strategist` |
| 6 Operate | `performance-optimizer`, `seo-specialist` |

For full phase playbooks, read `.claude/skills/daan-strategy/reference/playbooks/`.
