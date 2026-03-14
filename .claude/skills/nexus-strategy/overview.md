# NEXUS Overview

## What NEXUS Solves

Individual agents are powerful but uncoordinated. Without NEXUS, multi-agent work produces conflicting architectural decisions, duplicated effort, quality gaps at handoff boundaries, and no shared context.

**NEXUS eliminates these failure modes** by defining who activates at each phase, what they produce, when they hand off, how quality is verified, and why each agent exists in the pipeline.

## Core Principles

| Principle | Rule |
|-----------|------|
| Pipeline Integrity | No phase advances without passing its quality gate |
| Context Continuity | Every handoff carries full context — no agent starts cold |
| Parallel Execution | Independent workstreams run concurrently to compress timelines |
| Evidence Over Claims | Quality assessments require proof, not assertions |
| Fail Fast, Fix Fast | Maximum 3 retries per task before escalation |

## Choose Your Mode

| Scenario | Mode | Agents | Time |
|----------|------|--------|------|
| Build a complete product from scratch | **NEXUS-Full** | All | 12–24 weeks |
| Build a feature or MVP | **NEXUS-Sprint** | 15–25 | 2–6 weeks |
| Execute a specific task (bug, audit, campaign) | **NEXUS-Micro** | 5–10 | 1–5 days |

## 7 Phases

```
Phase 0 — Discovery        Research, market intelligence, user insights
Phase 1 — Strategy         Architecture, sprint planning, brand foundations
Phase 2 — Foundation       Infrastructure, scaffolding, base systems
Phase 3 — Build            Dev↔QA loops, iterative implementation
Phase 4 — Hardening        Quality gates, performance, compliance
Phase 5 — Launch           Growth, marketing, deployment
Phase 6 — Operate          Analytics, monitoring, continuous improvement
```

---

## Activation Prompts

### NEXUS-Full

```
Activate Agents Orchestrator in NEXUS-Full mode.

Project: [PROJECT NAME]
Specification: [DESCRIPTION OR LINK]

Execute the complete NEXUS pipeline:
- Phase 0: Discovery
- Phase 1: Strategy
- Phase 2: Foundation
- Phase 3: Build (Dev↔QA loops)
- Phase 4: Hardening
- Phase 5: Launch
- Phase 6: Operate

Quality gates between every phase. Evidence required for all assessments.
Maximum 3 retries per task before escalation.
```

### NEXUS-Sprint

```
Activate Agents Orchestrator in NEXUS-Sprint mode.

Feature/MVP: [DESCRIPTION]
Timeline: [TARGET WEEKS]

Team: PM, Design, Engineering, QA, Analytics.
Begin at Phase 1 (skip Discovery).
Run Dev↔QA loops for all implementation tasks.
Reality Checker approval required before launch.
```

### NEXUS-Micro

```
Activate Agents Orchestrator in NEXUS-Micro mode.

Task: [SPECIFIC TASK]
Scope: [WHAT NEEDS TO HAPPEN]

Activate only the agents needed for this task.
Evidence Collector verifies outcomes.
```

---

## Key Agents in the Pipeline

| Agent | Role |
|-------|------|
| `specialized-agents-orchestrator` | Pipeline controller — activates and coordinates all others |
| `testing-reality-checker` | Final quality authority — defaults to "NEEDS WORK" |
| `testing-evidence-collector` | Captures screenshots, test results, and evidence |
| `product-trend-researcher` | Phase 0 intelligence |
| `design-ux-researcher` | Phase 0 user insights |
| `design-ux-architect` | Phase 1 experience architecture |
| `design-brand-guardian` | Brand consistency across all phases |
| `testing-performance-benchmarker` | Phase 4 quantitative assessment |

For full doctrine see `reference/nexus-strategy.md`.
For phase-by-phase execution see `reference/playbooks/`.
