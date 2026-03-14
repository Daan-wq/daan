---
auto_execution_mode: 0
description: End-to-end SaaS bouw workflow. Auth, billing, dashboard, onboarding, team management. Extends /website voor SaaS-specifieke features.
---

# /saas — SaaS Application Workflow

Complete SaaS-bouw workflow: van idee tot productie-klare SaaS applicatie.
Combineert /website design-first approach met SaaS-specifieke fases voor auth, billing, dashboard en onboarding.

**Basis:** `/website` workflow (design fases) + SaaS-specifieke fases 7-12.

---

## Fases 0-6: /website Workflow (Design & Build)

> **Voer fases 0-6 van `/website` uit** met deze SaaS-aanpassingen:

### Phase 0 — Extra voor SaaS

Bij Step 0.1 (Context Intake), verzamel ook:
- **Business model:** Freemium, trial, usage-based, flat-rate?
- **Target audience:** B2B, B2C, prosumer?
- **Pricing tiers:** Hoeveel plans? Welke features per tier?
- **Auth vereisten:** Social login? SSO? MFA? Team/org support?
- **Billing provider:** Stripe, Lemon Squeezy, of anders?

### Phase 2.5 — Extra design previews

Genereer ook Nano Banana previews voor:
- Pricing page (plan vergelijking)
- Dashboard (main app interface)
- Onboarding flow
- Settings page (account, billing, team)

### Phase 3 — Extra architectuur

Bij Step 3.2 (Technical Architecture), voeg toe:
- Multi-tenancy strategie (shared DB met tenant_id)
- Auth provider keuze + RBAC schema
- Billing integratie architectuur
- Email provider keuze

---

## Phase 7 – Auth Setup

**Skill:** `auth-patterns`

### Step 7.1 — Provider Selectie & Setup

- **Decision:** Kies auth provider op basis van requirements
  - Teams/orgs nodig → Clerk
  - Supabase project → Supabase Auth
  - Budget-bewust → NextAuth.js
- **Installatie:** Provider SDK + configuratie
- **ENV vars:** Auth secrets in `.env.local`

### Step 7.2 — Auth Implementatie

- **Bestanden:**
  - `lib/auth/` — Auth client configuratie
  - `middleware.ts` — Route protection
  - `app/(auth)/login/page.tsx` — Login pagina
  - `app/(auth)/signup/page.tsx` — Signup pagina
  - `app/(auth)/forgot-password/page.tsx` — Wachtwoord reset
- **Features:**
  - Email/password login
  - Social login (Google, GitHub — indien gewenst)
  - Email verificatie
  - Wachtwoord reset flow
  - Protected routes (middleware)

### Step 7.3 — RBAC (Role-Based Access)

- **Schema:** Users → Roles → Permissions
- **Implementatie:**
  - Role check middleware
  - Permission guards op API routes
  - UI conditioneel op basis van role

---

## Phase 8 – Database & Multi-Tenancy

**Skills:** `database-design`, `supabase-patterns`, `prisma-expert`

### Step 8.1 — Schema Design

- **Core tabellen:**
  - `users` — Auth user data
  - `organizations` / `teams` — Tenant/org
  - `memberships` — User ↔ Org relatie + role
  - `subscriptions` — Billing status per org
  - `plans` — Pricing plan definities
- **Multi-tenancy:** `org_id` kolom op alle tenant-scoped tabellen
- **RLS:** (Supabase) Row Level Security policies per tabel

### Step 8.2 — Migraties

- Schrijf en run initiële migratie
- Type generatie (`database.types.ts` of Prisma client)

---

## Phase 9 – Billing Integratie

**Skill:** `billing-integration`

### Step 9.1 — Stripe Setup

- **Installatie:** `npm install stripe @stripe/stripe-js`
- **ENV:** `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- **Stripe Dashboard:** Producten en prijzen aanmaken

### Step 9.2 — Checkout & Portal

- **Bestanden:**
  - `lib/stripe/client.ts` — Stripe client
  - `app/api/stripe/checkout/route.ts` — Checkout sessie
  - `app/api/stripe/portal/route.ts` — Customer portal
  - `app/api/stripe/webhooks/route.ts` — Webhook handler
- **Webhook events:**
  - `checkout.session.completed` → maak subscription aan
  - `customer.subscription.updated` → sync plan wijzigingen
  - `customer.subscription.deleted` → revoke access
  - `invoice.payment_failed` → notify user

### Step 9.3 — Pricing Page

- **Route:** `/pricing`
- **Componenten:** Plan cards, feature vergelijking, CTA buttons
- **Data:** Plan info uit config of Stripe Products API

---

## Phase 10 – Dashboard & App Features

**Skills:** `frontend-design`, `react-patterns`

### Step 10.1 — Dashboard Layout

- **Route:** `/dashboard`
- **Layout:** Sidebar navigation + main content area
- **Componenten:**
  - Sidebar (nav items, org switcher, user menu)
  - Header (breadcrumbs, search, notifications)
  - Dashboard home (stats, recent activity, quick actions)

### Step 10.2 — Settings Pages

- **Routes:**
  - `/settings/profile` — Naam, email, avatar
  - `/settings/billing` — Plan, invoices, upgrade (Stripe Portal)
  - `/settings/team` — Members, invites, roles
  - `/settings/notifications` — Email preferences
  - `/settings/api-keys` — (optioneel) Developer API keys

### Step 10.3 — Core App Pages

- Bouw de kernfunctionaliteit van de SaaS (project-specifiek)
- Volg de `implementation_plan.md` uit Phase 3

---

## Phase 11 – Onboarding Flow

**Skill:** `saas-patterns`

### Step 11.1 — Onboarding Wizard

- **Route:** `/onboarding`
- **Stappen:**
  1. Complete profiel (naam, avatar)
  2. Maak eerste [resource] aan
  3. Nodig teamlid uit (optioneel)
  4. Kies plan / start trial
- **Tracking:** Sla onboarding voortgang op in database
- **Redirect:** Na voltooiing → dashboard

### Step 11.2 — Email Setup

**Skill:** `email-patterns`

- **Provider:** Resend + React Email
- **Templates:**
  - Welcome email (na signup)
  - Email verificatie
  - Team invite
  - Trial expiring reminder
  - Payment failed notification

---

## Phase 12 – SaaS Verificatie

Activeer `verifier` agent (`.claude/agents/verifier.md`):

### Step 12.1 — Auth Flow Testing

| Test | Verwacht |
|---|---|
| Signup → email verificatie → login | Account aangemaakt, geverifieerd |
| Social login (Google) | Redirect + account aangemaakt |
| Password reset | Email verstuurd, nieuw wachtwoord werkt |
| Protected route zonder login | Redirect naar login |
| Role-based access | Juiste content per role |

### Step 12.2 — Billing Flow Testing

| Test | Verwacht |
|---|---|
| Checkout → betaling → subscription | Access tot betaald plan |
| Webhook: subscription.updated | Plan wijziging gesynchroniseerd |
| Webhook: payment_failed | User genotificeerd |
| Customer Portal | Subscription beheer werkt |
| Free tier → upgrade → downgrade | Plan wijzigingen correct |

### Step 12.3 — Screenshot Verificatie

- Screenshots van alle SaaS-pagina's (desktop + mobile)
- Stuur naar gebruiker → **WACHT** op feedback

---

## Referenties

| Bestand | Rol |
|---|---|
| `/website` workflow | Basis (fases 0-6) |
| `.claude/skills/auth-patterns/` | Auth strategie |
| `.claude/skills/billing-integration/` | Stripe integratie |
| `.claude/skills/saas-patterns/` | SaaS architectuur |
| `.claude/skills/supabase-patterns/` | Supabase specifiek |
| `.claude/skills/email-patterns/` | Email integratie |
| `.claude/agents/verifier.md` | Quality gate |
