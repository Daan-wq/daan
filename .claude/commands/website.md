---
auto_execution_mode: 0
description: Design-first webdesign workflow met Nano Banana design preview, iteratieve user feedback en post-build screenshot verificatie. Gebaseerd op creative-prod.md uit de .daan toolkit.
---

# /website — Design-First Web Development Workflow

Complete webdesign workflow: van businesscontext tot live website.
Twee user-verificatiemomenten: design preview (vóór build) en screenshot check (na build).

**Basis:** `.claude/commands/creative-prod.md` (Webfabriek Antigravity Kit)

---

## Phase 0 – Context Intake & Validation

Lees en volg `.claude/commands/creative-prod.md` Phase 0 volledig:

1. **Step 0.1** — Ingest Business Context (`bedrijfscontext.md`)
   - Identificeer ontbrekende assets (logo's, copy, brand guidelines)
   - Als kritieke assets missen → **STOP**, vraag aan gebruiker
2. **Step 0.2** — Establish One True Goal → `business_intent.md`
3. **Step 0.3** — Generate Image Inventory → `image_inventory.md`
4. **Step 0.4** — Strategic Asset Sourcing (Unsplash priority, client images first)

---

## Phase 1 – Divergent Exploration

Lees `.claude/commands/creative-prod.md` Phase 1:

1. **Step 1.1** — Radical Research Scan (5 parallel searches)
   - Sector Clichés, Contrast Industries, Typography Psych, Color/Emotion Map, Conversion Patterns
   - Skills: `ui-ux-pro-max`, `geo-fundamentals`
   - Output: `research_intel.json`

---

## Phase 2 – Direction & Commitment

Lees `.claude/commands/creative-prod.md` Phase 2:

1. **Step 2.0** — Template Ingestion (als `pageTemplate1/` bestaat → skip 2.1-2.3)
2. **Step 2.1** — Generate Decision Matrix (questionnaire)
3. **Step 2.2** — User Direction Input
4. **Step 2.3** — Synthesize Design Commitment → `design_concept.md`
5. **Step 2.4** — Lock System Tokens → `STYLE_LOCK.json`
6. **Step 2.5** — The Red Button (GO/NO-GO gate)

---

## Phase 2.5 – NANO BANANA DESIGN PREVIEW ⭐ NIEUW

> **Dit is het eerste user-verificatiemoment.** De gebruiker ziet het design VÓÓR de build begint.

### Step 2.5.1 — Design Image Generatie

- **Action:** Genereer een design preview image via Nano Banana (image generator)
- **Per pagina in `ROUTE_MAP.md`:**
  1. Combineer `design_concept.md` + `STYLE_LOCK.json` + `copy_map.md` (als beschikbaar)
  2. Beschrijf de visuele layout als image prompt voor Nano Banana:
     - Kleurenpalet uit `STYLE_LOCK.json`
     - Typography keuzes
     - Layout structuur (hero, sections, footer)
     - Sfeer en stijl uit `design_concept.md`
  3. Genereer de image
  4. Sla op als `design_previews/{page-name}-preview.png`
- **Output:** Design preview images per pagina

### Step 2.5.2 — User Review & Feedback

- **Action:** Presenteer ALLE design previews aan de gebruiker
- **Formaat:**
  ```
  📐 Design Preview: {pagina naam}
  [image preview]
  
  Stijl: {design_concept samenvatting}
  Kleuren: {STYLE_LOCK kleurenpalet}
  
  💬 Geef je feedback op dit design. Wat wil je anders?
  ```
- **WACHT** op gebruiker-comments
- **Decision:**
  - Als feedback → verwerk, regenereer preview, toon opnieuw
  - Als goedgekeurd → **PROCEED** naar Phase 3
  - Maximaal 3 iteraties per pagina

---

## Phase 3 – Narrative & Architecture

Lees `.claude/commands/creative-prod.md` Phase 3:

1. **Step 3.1** — Copy & Voice Mapping → `copy_map.md`
2. **Step 3.2** — Technical Architecture Plan → `implementation_plan.md`
3. **Step 3.3** — Feedback Integration (optioneel)

---

## Phase 4 – Production (The Build Loop)

Lees `.claude/commands/creative-prod.md` Phase 4 volledig. Key stappen:

1. **Step 4.1** — Initialize Project (Next.js, Tailwind, Framer Motion)
2. **Step 4.2** — Component Implementation Loop (2-layer template system)
3. **Step 4.3** — Milestone Governor Check (50% en 100%)
4. **Step 4.4** — Exception Protocol (als STYLE_LOCK moet worden gebroken)
5. **Step 4.5** — Motion Enhancement (scroll reveals, micro-interactions)

**Alle guard prompts en automation rules uit creative-prod.md zijn van toepassing.**

---

## Phase 4.5 – POST-BUILD SCREENSHOT VERIFICATIE ⭐ NIEUW

> **Dit is het tweede user-verificatiemoment.** De gebruiker ziet de gebouwde pagina.

### Step 4.5.1 — Screenshot Generatie

- **Action:** Na de build, maak screenshots van elke gebouwde pagina
- **Protocol:**
  1. Start dev server (`npm run dev`)
  2. Voor elke pagina in `ROUTE_MAP.md`:
     - Navigeer naar de pagina
     - Maak full-page screenshot (desktop 1440px)
     - Maak mobile screenshot (375px)
     - Sla op als `build_screenshots/{page-name}-desktop.png` en `{page-name}-mobile.png`
  3. Als design previews beschikbaar (Phase 2.5):
     - Vergelijk design preview met build screenshot
     - Noteer visuele afwijkingen

### Step 4.5.2 — User Review & Feedback

- **Action:** Stuur screenshots naar gebruiker met vergelijking
- **Formaat:**
  ```
  📸 Build Screenshot: {pagina naam}
  
  Desktop (1440px): [screenshot]
  Mobile (375px): [screenshot]
  
  📐 Design vs Build afwijkingen: {lijst of "Geen afwijkingen"}
  
  💬 Geef je feedback. Wat wil je anders?
  ```
- **WACHT** op gebruiker-comments
- **Decision:**
  - Als feedback → verwerk wijzigingen, rebuild, nieuwe screenshots, toon opnieuw
  - Als goedgekeurd → **PROCEED** naar Phase 5
  - Maximaal 2 iteraties

---

## Phase 5 – Verification & Feedback

Lees `.claude/commands/creative-prod.md` Phase 5:

1. **Step 5.1** — Pre-Deploy Sanity Check (Extended)
   - Technical: `npm run lint`, `npm run build`
   - Performance: Lighthouse ≥ 90
   - SEO: Lighthouse SEO ≥ 90
   - Accessibility: Lighthouse Accessibility ≥ 90
   - UX: Mobile menu, links, CTA visibility
2. **Step 5.2** — Deploy Preview (Vercel)

**NIEUW:** Activeer de `verifier` agent (`.claude/agents/verifier.md`) voor automatische quality gate.

3. **Step 5.3** — Directed Refinement (1-Shot Loop)
   - User reviews preview
   - Max 3 categorieën feedback: Type, Space, Motion
   - Geen nieuwe features

---

## Phase 6 – Closure & Handover

Lees `.claude/commands/creative-prod.md` Phase 6:

1. **Step 6.1** — Final Scope Audit
2. **Step 6.2** — Post-Mortem & Success Definition → `SUCCESS_METRICS.md`
3. **Step 6.3** — Project Close → `walkthrough.md` → **STOP**

---

## Referenties

| Bestand | Rol |
|---|---|
| `.claude/commands/creative-prod.md` | Basis workflow (alle fases) |
| `.claude/agents/verifier.md` | Quality gate (Phase 4.5, 5) |
| `.claude/skills/frontend-design/` | UI/UX patterns |
| `.claude/skills/seo-fundamentals/` | SEO checks |
| `.claude/commands/ui-ux-pro-max.md` | Design intelligence |
