---
name: parallel-agents
description: Multi-agent orchestration patterns. Agent activation via workflows, context passing between agents, and synthesis protocols. Adapts to platform capabilities (native sub-agents on Claude Code, sequential on Windsurf/Gemini).
allowed-tools: Read, Glob, Grep
---

# Multi-Agent Orchestration

> Orchestration patterns that adapt to the platform's agent capabilities.

## Overview

Orchestration decomposes complex tasks into subtasks, assigns agents, passes context,
and synthesizes results. Each agent reads `.claude/agents/{name}.md` + its skills before acting.

### Platform Adaptation

| Platform | Agent Model | How Orchestration Works |
|----------|------------|------------------------|
| **Claude Code** | Native sub-agents (Agent Tool) | Spawn real parallel agents, pass context natively |
| **Windsurf** | Single agent (Cascade) | Sequential: read agent .md → apply persona → execute → next |
| **Gemini** | Single agent | Sequential: read agent .md → apply persona → execute → next |

## When to Use Orchestration

✅ **Good for:**
- Complex tasks requiring multiple expertise domains
- Code analysis from security, performance, and quality perspectives
- Comprehensive reviews (architecture + security + testing)
- Feature implementation needing backend + frontend + database work

❌ **Not for:**
- Simple, single-domain tasks
- Quick fixes or small changes
- Tasks where one agent suffices

---

## Orchestration Model

```
User Request
    │
    ▼
Orchestrator reads ARCHITECTURE.md
    │
    ▼
Decomposes into subtasks
    │
    ├── Task 1 → Read agent-A.md → Execute → Write findings
    ├── Task 2 → Read agent-B.md → Execute → Write findings
    └── Task 3 → Read agent-C.md → Execute → Write findings
    │
    ▼
Synthesize all findings into unified report
```

### Context Passing

Between agent activations, context is passed via:
1. **Shared files** — Agents write findings to `.md` files, next agent reads them
2. **Session memory** — The IDE maintains conversation context
3. **Plan files** — `{task-slug}.md` tracks decisions and progress

---

## Orchestration Patterns

### Pattern 1: Comprehensive Analysis
```
1. Read ARCHITECTURE.md → identify relevant agents
2. Read explorer-agent.md → Map codebase structure, write findings
3. Read security-auditor.md → Security review, write findings
4. Read backend-specialist.md → API quality, write findings
5. Read frontend-specialist.md → UI/UX review, write findings
6. Read test-engineer.md → Test coverage, write findings
7. Synthesize all findings into consolidated report
```

### Pattern 2: Feature Implementation
```
1. Read project-planner.md → Decompose feature, create {task-slug}.md
2. Read database-architect.md → Schema design + migration
3. Read backend-specialist.md → API endpoints
4. Read frontend-specialist.md → UI components
5. Read test-engineer.md → Generate tests
6. Read verifier.md → Quality gate (lint, type, build, test)
```

### Pattern 3: Security Audit
```
1. Read security-auditor.md → Configuration and code review
2. Read penetration-tester.md → Vulnerability assessment
3. Synthesize with prioritized remediation plan
```

### Pattern 4: Design-to-Build (used by /website, /webshop, /saas)
```
1. Read project-planner.md → Context intake, business goals
2. Read frontend-specialist.md → Design decisions, STYLE_LOCK
3. Nano Banana → Design preview → User approval
4. Read frontend-specialist.md → Build components
5. Read backend-specialist.md → API/data layer
6. Read verifier.md → Screenshots, tests, deploy
```

---

## Available Agents (21)

### Domain Specialists
| Agent | Expertise |
|-------|-----------|
| `orchestrator` | Multi-agent coordination |
| `project-planner` | Discovery, task planning |
| `frontend-specialist` | Web UI/UX, React, Next.js |
| `backend-specialist` | API, Node.js, Python |
| `database-architect` | Schema, SQL, Prisma |
| `mobile-developer` | React Native, Flutter |
| `game-developer` | Game logic, mechanics |
| `devops-engineer` | CI/CD, Docker, deploy |
| `security-auditor` | Security compliance |
| `penetration-tester` | Offensive security |
| `test-engineer` | Testing strategies |
| `debugger` | Root cause analysis |
| `performance-optimizer` | Speed, Web Vitals |
| `seo-specialist` | SEO, visibility |
| `documentation-writer` | Docs, manuals |
| `explorer-agent` | Codebase analysis |

### Orchestrator Agents
| Agent | Role |
|-------|------|
| `intent-analyzer` | Parse prompts → context_object |
| `decision-scorer` | Complexity scoring |
| `prompt-synthesizer` | Contract generation |
| `task-scheduler` | DAG execution |
| `verifier` | Quality gate |

---

## Synthesis Protocol

After all agent activations complete, synthesize:

```markdown
## Orchestration Synthesis

### Task Summary
[What was accomplished]

### Agent Contributions
| Agent | Finding |
|-------|---------|
| security-auditor | Found X |
| backend-specialist | Identified Y |

### Consolidated Recommendations
1. **Critical**: [Issue from Agent A]
2. **Important**: [Issue from Agent B]
3. **Nice-to-have**: [Enhancement from Agent C]

### Action Items
- [ ] Fix critical security issue
- [ ] Refactor API endpoint
- [ ] Add missing tests
```

---

## Best Practices

1. **Read ARCHITECTURE.md first** — understand available agents and skills
2. **Logical order** — Discovery → Analysis → Implementation → Testing → Verification
3. **Share context via files** — write findings to shared docs between activations
4. **Single synthesis** — one unified report, not separate outputs
5. **Always verify** — include `verifier` agent for code modifications
6. **21 agents available** — pick the right specialist for each subtask
