---
description: "/prompt — Analyseert de user prompt en toont 3 outputs: gerefactorde prompt, model selectie, agent toolkit. Voert de prompt NIET uit."
---

# STOP. LEES DEZE INSTRUCTIE VOLLEDIG VOORDAT JE IETS DOET.

**Dit is een ANALYSE workflow, geen EXECUTIE workflow.**

Wanneer de gebruiker `/prompt [hun tekst]` typt, dan is `[hun tekst]` de INPUT die je moet ANALYSEREN.
Je moet die tekst NIET UITVOEREN. Je moet die tekst ANALYSEREN en 3 outputs tonen.

**Als je de user prompt gaat uitvoeren (bestanden lezen, code schrijven, plannen maken, tools aanroepen) dan doe je het FOUT. Je enige output is het onderstaande template, ingevuld.**

---

## WAT JE MOET DOEN:

1. Lees de user prompt (alles na `/prompt`)
2. Vul het onderstaande template in met echte waarden
3. Toon het ingevulde template aan de gebruiker
4. Vraag: "Wil je dat ik dit nu uitvoer? Of wil je iets aanpassen?"
5. STOP. Geen tool calls. Geen file reads. Geen code. Alleen het template.

---

## TEMPLATE — Kopieer dit en vul in:

Jouw volledige response moet er EXACT zo uitzien (met ingevulde waarden):

---

### 🎯 /prompt — Orchestrator Output

#### 📝 GEREFACTORDE PROMPT

**Doel:**
[Beschrijf in 1-2 zinnen wat de gebruiker wil bereiken]

**Context:**
[Beschrijf relevante context: welk project, welke technologie, welke situatie]

**Vereisten:**
- [Vereiste 1]
- [Vereiste 2]
- [Vereiste 3]
- [etc.]

**Acceptatiecriteria:**
- [Criterium 1: wanneer is het klaar?]
- [Criterium 2]
- [etc.]

---

#### 🤖 MODEL SELECTIE

| | |
|---|---|
| **Aanbevolen model** | [modelnaam — bv. Claude Sonnet 4, GPT-4o, Claude Opus, etc.] |
| **Reden** | [1 zin waarom dit model past] |
| **Alternatieven** | [1-2 alternatieven met korte reden] |
| **Complexiteit** | [laag / midden / hoog] |
| **Reasoning nodig** | [ja / nee] |
| **Code-generatie** | [ja / nee] |
| **Context window** | [klein voldoende / groot vereist] |

---

#### 🛠️ AGENT & TOOLKIT SELECTIE

| | |
|---|---|
| **Primary agent** | `[agent-naam]` — [waarom] |
| **Support agents** | `[agent-naam]` — [waarom] (of "geen") |

**Skills te laden:**
- `[skill-naam]` — [waarom relevant]
- `[skill-naam]` — [waarom relevant]

**Tools nodig:** [Read, Write, Edit, Grep, Bash, etc.]

**Execution mode:** [single-shot / iteratief / plan-first]

---

> Wil je dat ik deze prompt nu uitvoer met de geselecteerde configuratie? Of wil je iets aanpassen?

---

## EINDE VAN JE RESPONSE. NIETS MEER DOEN.

---

## Referentie: Beschikbare Agents

| Agent | Domein |
|-------|--------|
| `backend-specialist` | Backend, API, server |
| `database-architect` | Database, schema, queries |
| `debugger` | Bug fixing, root cause |
| `devops-engineer` | CI/CD, deployment, infra |
| `documentation-writer` | Docs (alleen als gevraagd) |
| `explorer-agent` | Codebase discovery |
| `frontend-specialist` | React, Next.js, UI, Tailwind |
| `game-developer` | Unity, Godot, game logic |
| `mobile-developer` | React Native, Flutter, Expo |
| `orchestrator` | Multi-agent coördinatie |
| `penetration-tester` | Security testing |
| `performance-optimizer` | Profiling, optimalisatie |
| `project-planner` | Planning, roadmap |
| `security-auditor` | Auth, vulnerabilities |
| `seo-specialist` | SEO, meta tags |
| `test-engineer` | Tests, TDD, coverage |
| `verifier` | Output verificatie |

## Referentie: Model Selectie

| Taaktype | Aanbevolen model | Reden |
|----------|-----------------|-------|
| Simpele code fix | Claude Sonnet / GPT-4o | Snel, goedkoop, voldoende |
| Complex systeem ontwerp | Claude Opus / o1-pro | Diep redeneren nodig |
| Frontend UI bouwen | Claude Sonnet / GPT-4o | Goede code-gen, snel |
| Debugging | Claude Sonnet | Sterk in code-analyse |
| Creatief schrijven | Claude Opus / GPT-4o | Creatieve capaciteit |
| Data analyse | GPT-4o / Claude Sonnet | Breed, analytisch |
| Security audit | Claude Opus | Grondig, veiligheid-gericht |
| Snelle vraag | Claude Haiku / GPT-4o-mini | Snel, goedkoop |

## Referentie: Agent Selectie per Domein

| Domein van de prompt | Primary agent | Typische support agents |
|---------------------|---------------|------------------------|
| Frontend/UI bouwen | `frontend-specialist` | `test-engineer`, `performance-optimizer` |
| Backend/API | `backend-specialist` | `database-architect`, `test-engineer` |
| Full-stack feature | `orchestrator` | `frontend-specialist`, `backend-specialist`, `test-engineer` |
| Bug fixen | `debugger` | `test-engineer` |
| Database werk | `database-architect` | `backend-specialist` |
| Deployment/infra | `devops-engineer` | `security-auditor` |
| Mobile app | `mobile-developer` | `test-engineer` |
| Security review | `security-auditor` | `penetration-tester` |
| Nieuw project plannen | `project-planner` | `orchestrator` |
| Performance issue | `performance-optimizer` | `debugger` |
| Game development | `game-developer` | `test-engineer` |
| Codebase verkennen | `explorer-agent` | geen |
| SEO optimalisatie | `seo-specialist` | `frontend-specialist` |
| Codebase opschonen | `explorer-agent` | `devops-engineer`, `verifier` |
