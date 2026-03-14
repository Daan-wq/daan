---
description: webdesign workflow that uses other workflows and skills in the .daan toolkit
---

# Workflow v3 – Executable Plan

## Phase 0 – Context Intake & Validation
Step 0.1 – Ingest Business Context & Constraints
- Action: Read and validate existing business context. Identify missing critical assets (logos, copy, brand guidelines) or external dependencies.
- Command / Skill: `read_file`, `brainstorming` (Context Check)
- Reads: `bedrijfscontext.md`
- Writes: `context_gap_analysis.md`, `asset_request_list.md`
- Decision: If critical assets missing → **STOP** & Request from User. If context complete → **GO**.

Step 0.2 – Establish One True Goal
- Action: Extract the single primary conversion goal and the non-negotiable user value. Define the "Business Reality".
- Command / Skill: `brainstorming` (Socratic Gate)
- Reads: `bedrijfscontext.md`
- Writes: `business_intent.md` (Format: One Goal, One Value, One Metric)
- Decision: None.

Step 0.3 – Generate Image Inventory
- Action: Generate complete asset inventory for all sections. Identify which images/icons are needed per section.
- Command / Skill: `read_file`
- Reads: `bedrijfscontext.md`, `pageTemplate1/pagePrompts/*.md`, `pageTemplate1/sectionPrompts/*.md`
- Writes: `image_inventory.md`
- Reference: `templates/image_inventory.md`
- Decision: None.

Step 0.4 – Strategic Asset Sourcing (Unsplash Priority)
- Action: For EACH asset in `image_inventory.md`, resolve the image source using this priority:
  1. **Client Images First:** Scan `/images/` folder. Match by filename keywords (section name, context, type).
     - Example: For hero of painter → match `hero-painting.jpg`, `exterior-work.png`, etc.
  2. **Unsplash API (If No Client Match):** 
     - Construct query: `{industry} {section_context} professional`
     - Call: `https://api.unsplash.com/search/photos?query=...&per_page=3`
     - Headers: `Authorization: Client-ID ${UNSPLASH_ACCESS_KEY}`
     - Select first result with width ≥ 1200px. Use `urls.regular`.
     - Download to `/public/images/unsplash-{section}-{hash}.jpg`.
  3. **Local Placeholder (Fallback Only):** Use `/placeholderAssets/` if Unsplash fails.
- Command / Skill: `read_file`, Unsplash API (direct fetch)
- Reads: `image_inventory.md`, `/images/*`, `bedrijfscontext.md`
- Writes: `/public/images/*`, Updated `image_inventory.md` with resolved paths
- Reference: `templates/unsplash_sourcing.md`
- **ENV REQUIRED:** `UNSPLASH_ACCESS_KEY` in `.env.local` (see `templates/.env.template`)
- Decision: Log each resolution (client/unsplash/placeholder) in `asset_resolution_log.md`.

## Phase 1 – Divergent Exploration
Step 1.1 – Radical Research Scan
- Action: Execute 5 parallel searches: Sector Clichés (to avoid), Contrast Industries, Typography Psych, Color/Emotion Map, and Conversion Patterns for likely styles.
- Command / Skill: `ui-ux-pro-max` (workflow), `geo-fundamentals`
- Reads: `bedrijfscontext.md`, `business_intent.md`
- Writes: `research_intel.json`
- Decision: None.

## Phase 2 – Direction & Commitment
Step 2.0 – Template Ingestion (Priority Override)
- Action: Check for files in `pageTemplate1/pagePrompts/` and `pageTemplate1/sectionPrompts/` directories.
- Command / Skill: `bash-linux`, `read_file`
- Reads: `pageTemplate1/pagePrompts/*.md`, `pageTemplate1/sectionPrompts/*.md`
- Writes: `ROUTE_MAP.md`
- Decision: If templates found → Create `ROUTE_MAP.md` with the following structure:
    ```
    ## Route: /
    - PagePrompt: pagePrompts/landing.md
    - Sections: [navbar, hero-visual, trust-strip, feature-stack, ...]
    ```
    **DO NOT SUMMARIZE** the section content. Only list section names from the pagePrompt.
    **SKIP** Steps 2.1, 2.2, 2.3. Jump to Step 2.4.
    - **Route Mapping Rules:**
      - `landing.md` → `/`
      - `overOns.md` → `/aanpak` or `/over-ons`
      - `cases.md` → `/impressies` or `/portfolio`
      - `contact.md` → `/contact`
      - `diensten.md` → `/diensten`
      - `blog.md` → `/blog` (index page)
      - `blogArtikel.md` → `/blog/[slug]` (dynamic route)
      - `pricing.md` → `/prijzen` (if applicable)
      - **Always add:** `/privacy`, `/not-found`

Step 2.1 – Generate Decision Matrix
- Action: Create a questionnaire based on research that forces trade-offs: Clarity vs Intrige, Safe vs Contrast, Convention vs Conversion. Include "Risk Profile" slider (0-10).
- Command / Skill: `frontend-specialist`
- Reads: `research_intel.json`, `business_intent.md`
- Writes: `DESIGN_QUESTIONNAIRE.md`
- Decision: Await User Input.

Step 2.2 – User Direction Input
- Action: User fills out the questionnaire.
- Command / Skill: `notify_user`
- Reads: `DESIGN_QUESTIONNAIRE.md`
- Writes: `DESIGN_QUESTIONNAIRE.md` (completed)
- Decision: User submits.

Step 2.3 – Synthesize Design Commitment
- Action: Translate answers into a conceptual direction. Apply "Anti-Safe Harbor" check (Reject if too generic). Apply "Clarity Governor" check (Reject if too chaotic relative to Risk Score).
- Command / Skill: `frontend-specialist`, `frontend-design`
- Reads: `DESIGN_QUESTIONNAIRE.md`
- Writes: `design_concept.md`
- Decision: If "AI Slop" detected → **REWRITE** internally. If Valid → **PROCEED**.

Step 2.4 – Lock System Tokens
- Action: Create the technical contract. Define ONLY: `radius`, `spacing_scale`, `color_tokens`, `typography_scale`, `motion_easing`, `layout_logic`. No rationale/text.
- **CONSTRAINT:** Darkest color token MUST be `#14352c` (or lighter). Do NOT use `#0c221d`.
- Command / Skill: `frontend-specialist`
- Reads: `design_concept.md` OR `ROUTE_MAP.md`
- Writes: `STYLE_LOCK.json`
- Decision: None.

Step 2.5 – The Red Button (Decision Gate)
- Action: Present `design_concept.md`, `business_intent.md` and `STYLE_LOCK.json` to user. Ask for explicit GO/NO-GO.
- Command / Skill: `notify_user`
- Reads: `design_concept.md`, `STYLE_LOCK.json`
- Writes: `GO_NOGO_LOG.md`
- Decision: **GO** → Phase 3. **NO-GO** → Return to Step 2.1.

## Phase 3 – Narrative & Architecture
Step 3.1 – Copy & Voice Mapping
- Action: Generate headlines, microcopy tone, and CTA text based on `design_concept.md`. Ensure voice matches visual style (e.g. Brutalist = Direct).
- Command / Skill: `documentation-writer`, `seo-fundamentals`
- Reads: `design_concept.md`, `business_intent.md`
- Writes: `copy_map.md` (Headlines, CTAs, Tone Rules)
- **Copy Quality Checklist (Verify before proceeding):**
  - [ ] Hero subtext emphasizes personal involvement
  - [ ] Intake/inventory step explicitly mentions "vrijblijvend" (non-committal)
  - [ ] Case descriptions are result-oriented (what client achieved, not what you did)
  - [ ] Contact page includes reassurance ("We respond within X days")
- Decision: None.

Step 3.2 – Technical Architecture Plan
- Action: Map components, routes, and libraries. Include `STYLE_LOCK.json` as immutable reference. Define external dependencies (CMS, APIs).
- Command / Skill: `project-planner`, `architecture`
- Reads: `design_concept.md` OR `ROUTE_MAP.md`, `STYLE_LOCK.json`, `copy_map.md`
- Writes: `implementation_plan.md`
- Decision: None.

Step 3.3 – Feedback Integration (Optional)
- Action: If user provides analysis/feedback documents (`Analyse*.md`), integrate their recommendations into `implementation_plan.md` and `copy_map.md`.
- Command / Skill: `read_file`, `documentation-writer`
- Reads: `Analyse*.md` (user-provided)
- Writes: `implementation_plan.md` (updated), `copy_map.md` (updated)
- Decision: If feedback received → Integrate & continue. If no feedback → Skip.

## Phase 4 – Production (The Build Loop)
> [!IMPORTANT]
> **GUARD PROMPT: MANDATORY AUTOMATION ENFORCEMENT**
> **ROLE:** High-Fidelity UI Renderer & Motion Specialist.
> **MODE:** STRICT ADHERENCE to 2-Layer Template System + Automation Tools.
>
> **1. AUTOMATED ASSET SOURCING (Step 0.4):**
> - For EVERY missing image/icon: You MUST execute `scripts/fetch_unsplash_assets.js`.
> - Never use local placeholders if an Unsplash keyword search is possible.
> - Reference: `templates/unsplash_sourcing.md`.
>
> **2. AUTOMATED MOTION INJECTION (Step 4.5):**
> - Every section MUST have viewport-based scroll reveals.
> - Every button/card MUST have hover/tap micro-interactions.
> - This is a REQUIRED transformation pass after rendering.
> - Reference: `templates/motion_enhancement.md`.
>
> **3. AUTOMATED BACKGROUND ALTERNATION:**
> - NO two consecutive sections may have the same `Background Lightness`.
> - Check lightness BEFORE rendering each section.
> - If `white` follows `white`: Force the second to `off-white`.
> - If `light` follows `light`: Force the second to `medium`.
> - Reference: `templates/contrast_audit.md`.
>
> **4. MANDATORY GOOGLE MAPS:**
> - `location-info-split` section MUST use the functional Google Maps iframe component.
> - API key MUST be read from `.env.local`.
>
> **5. MODULAR blueprint INJECTION:**
> - Always read `pagePrompts/*.md` for order and `sectionPrompts/*.md` for mechanical spec.
> - DO NOT IMPROVISE. If a detail is not in the prompt, it does not exist.

Step 4.1 – Initialize Project
- Action: Scaffold project with Vercel. Install dependencies. **Create SEO infrastructure & Core Config:**
  - **REQUIRED DEPENDENCIES:** `tailwindcss`, `framer-motion`, `clsx`, `tailwind-merge`.
  - `lib/seo.ts` with `generateMetadata()` helper and `siteConfig` constants
  - `app/sitemap.ts` with all routes
  - `app/robots.ts` with allow/disallow rules
  - Add `metadataBase` to `app/layout.tsx`
  - Create `.nvmrc` (v20) for Node version pinning.
  - Create `.env.example` with placeholders (SMTP_*, NEXT_PUBLIC_SITE_URL).
  - [NEW] `types/content.ts`: Standard interfaces for NavLink, Service, CaseProject, ProcessStep, BlogPost, ContactFormData.
- Command / Skill: `app-builder`
- Reads: `implementation_plan.md`
- Writes: Project Files
- Decision: None.

Step 4.2 – Component Implementation Loop (Automated Polish)
- Action: Build components in batches using the 2-layer template system + **Automated Tools**.
- **AUTOMATION RULES:**
    1. **Sourcing:** Use `scripts/fetch_unsplash_assets.js` for EVERY image requirement.
    2. **Alternation:** Force background variation between sections (refer to `contrast_audit.md`).
    3. **Maps:** Use API Key from `.env.local` for the Google Maps component.
- **CRITICAL PROTOCOL (Modular Blueprint Injection):**
    1. **Read pagePrompt:** Open `pageTemplate1/pagePrompts/[page].md` to get the section list.
    2. **For each section in the list:**
       - Read `pageTemplate1/sectionPrompts/[section-name].md`
       - Implement the section exactly as specified
       - Do NOT add layout details not present in the sectionPrompt
    3. **Assemble:** Combine sections in the exact order from the pagePrompt (Step 4.3 check).
    4. **Verify:** Same section (e.g. `navbar`) must render identically across all pages.

Step 4.1 – Initialize Project
- Action: Scaffold project with Vercel. Install dependencies. **Create SEO infrastructure & Core Config:**
  - **REQUIRED DEPENDENCIES:** `tailwindcss`, `framer-motion`, `clsx`, `tailwind-merge`.
  - `lib/seo.ts` with `generateMetadata()` helper and `siteConfig` constants
  - `app/sitemap.ts` with all routes
  - `app/robots.ts` with allow/disallow rules
  - Add `metadataBase` to `app/layout.tsx`
  - Create `.nvmrc` (v20) for Node version pinning.
  - Create `.env.example` with placeholders (SMTP_*, NEXT_PUBLIC_SITE_URL).
  - [NEW] `types/content.ts`: Standard interfaces for NavLink, Service, CaseProject, ProcessStep, BlogPost, ContactFormData.
- Command / Skill: `app-builder`
- Reads: `implementation_plan.md`
- Writes: Project Files
- Decision: None.

Step 4.2 – Component Implementation Loop
- Action: Build components in batches using the 2-layer template system.
- **CRITICAL PROTOCOL (Modular Blueprint Injection):**
    1. **Read pagePrompt:** Open `pageTemplate1/pagePrompts/[page].md` to get the section list.
    2. **For each section in the list:**
       - Read `pageTemplate1/sectionPrompts/[section-name].md`
       - Implement the section exactly as specified
       - Do NOT add layout details not present in the sectionPrompt
    3. **Assemble:** Combine sections in the exact order from the pagePrompt.
    4. **Verify:** Same section (e.g. `navbar`) must render identically across all pages.
- **ASSET FALLBACK RULE:** If any image/icon is not provided by client:
    - Use assets from `placeholderAssets/` directory
    - Copy required assets to project `public/` folder during build
    - Reference: `pageTemplate1/ASSET_INVENTORY.md` for mapping
- Command / Skill: `frontend-specialist`, `read_file`
- Reads: `STYLE_LOCK.json`, `copy_map.md`, `pageTemplate1/pagePrompts/[page].md`, `pageTemplate1/sectionPrompts/*.md`, `placeholderAssets/*`
- Writes: Component/Page Code
- **MANDATORY PAGES (Always include):**
  - `app/privacy/page.tsx` → Simple text page for Privacyverklaring
  - `app/not-found.tsx` → Custom 404 page (Client Component if interactive)
  - If `blog.md` template exists → `app/blog/page.tsx` + `app/blog/[slug]/page.tsx`
> [!TIP]
> **Naming Conflict Prevention:** When creating a page with `export async function generateMetadata()`, rename the imported helper:
> ```typescript
> import { generateMetadata as createMetadata } from "@/lib/seo";
> ```
- Decision: None.

Step 4.3 – Milestone Governor Check
- Action: Run automated audit ONLY at 50% and 100% of page completion. Check:
  1. `STYLE_LOCK` integrity?
  2. Clarity Governor (Over-stimulation)?
  3. Business Goal Visibility?
  4. **Contrast Rhythm Audit:** For each page, extract section lightness values and verify:
     - No two consecutive sections have the **SAME** background lightness (e.g. no white→white)
     - Valid sequence must alternate (e.g. white→off-white→white→dark)
     - At least one `dark` or `light` break per 4 sections
     - Reference: `templates/contrast_audit.md`
- Command / Skill: `frontend-design`, `systematic-debugging`
- Reads: Codebase, `STYLE_LOCK.json`, `business_intent.md`, `pageTemplate1/sectionPrompts/*.md`
- Writes: `audit_log.md`
- Decision: If Check Fail → **AUTO-FIX**. If Exception needed → Trigger **Exception Protocol**.

Step 4.4 – Exception Protocol (Conditional)
- Action: If STYLE_LOCK must be broken for specific impact (e.g. "Hero needs unique font"): Log rationale, User Approves, Update Code (NOT JSON).
- Command / Skill: `notify_user`
- Reads: `audit_log.md`
- Writes: `EXCEPTION_LOG.md`
- Decision: User Approval Required.

Step 4.5 – Motion Enhancement (Polish)
- Action: Systematically inject animations into the codebase.
- **Tasks:**
  1. Install `framer-motion`.
  2. Implement global page transitions in `template.tsx`.
  3. Apply scroll reveals to all major sections.
  4. Add micro-interactions to buttons and cards.
- Command / Skill: `frontend-specialist` (Motion Expert Role)
- Reads: Codebase, `templates/motion_enhancement.md`
- Writes: Updated Component Code
- Reference: `templates/motion_enhancement.md`
- Decision: None.

## Phase 5 – Verification & Feedback
Step 5.1 – Pre-Deploy Sanity Check (Extended)
- Action: Verify the following:
  1. **Technical:** `npm run lint`, `npm run build` pass without errors
  2. **Performance:** Lighthouse Performance ≥ 90
  3. **SEO:** Lighthouse SEO ≥ 90, verify local keywords in content
  4. **Accessibility:** Lighthouse Accessibility ≥ 90
  5. **UX:** Mobile menu works, all links functional, CTA visible above fold
  6. **Infrastructure:** sitemap.xml and robots.txt accessible
- Command / Skill: `lighthouse_audit.py`, `checklist.py`
- Reads: Codebase, Build output
- Writes: `verification_report.md`
- Decision: If any check fails → **FIX** before deploy.

Step 5.2 – Deploy Preview
- Action: Deploy to Vercel Preview environment.
- Command / Skill: `run_command` (vercel deploy)
- Reads: Build Output
- Writes: Deployment URL
- Decision: None.

Step 5.3 – Directed Refinement (The 1-Shot Loop)
- Action: User reviews Preview. Submits specific feedback DELTAS only (Max 3 categories: Type, Space, Motion). No new features.
- Command / Skill: `notify_user` (Request Review)
- Reads: `USER_FEEDBACK.md`
- Writes: Refined Code
- Decision: If changes requested → Execute & Re-deploy. Stop Loop after 1 iteration.

## Phase 6 – Closure & Handover
Step 6.1 – Final Scope Audit
- Action: Verify all items in `implementation_plan.md` are marked done. Verify no orphan pages.
- Command / Skill: `project-planner`
- Reads: `implementation_plan.md`
- Writes: `project_status.md`
- Decision: If incomplete → **ALERT**.

Step 6.2 – Post-Mortem & Success Definition
- Action: Define how to measure success moving forward (e.g. "Click rate on X"). Documen final known constraints.
- Command / Skill: `documentation-writer`
- Reads: `business_intent.md`
- Writes: `SUCCESS_METRICS.md`, `handover_notes.md`
- Decision: None.

Step 6.3 – Project Close
- Action: Mark project as COMPLETED. Output final walkthrough. Explicitly state: "Any further changes constitute a new Project Scope."
- Command / Skill: `task_boundary` (Complete)
- Reads: All artifacts
- Writes: `walkthrough.md`
- Decision: **STOP**.
