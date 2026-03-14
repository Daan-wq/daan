---
name: saas-patterns
description: SaaS application patterns. Multi-tenancy, onboarding, feature flags, usage tracking, team/org management. Use when building SaaS products.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# SaaS Patterns

> Architectural patterns for building production SaaS applications.
> **Think in terms of tenant isolation, growth loops, and operational simplicity.**

---

## 🎯 Selective Reading Rule

| File | Description | When to Read |
|------|-------------|--------------|
| `multi-tenancy.md` | Shared DB vs schema-per-tenant vs DB-per-tenant | Architecture |
| `onboarding.md` | Signup flow, activation, first-value-moment | User onboarding |
| `feature-flags.md` | LaunchDarkly, Vercel flags, custom flags | Feature management |
| `usage-tracking.md` | Metering, limits, quotas, overage handling | Usage-based billing |
| `team-management.md` | Orgs, invites, roles, permissions | Team features |
| `dashboard-patterns.md` | Admin dashboard, analytics, settings pages | Dashboard UI |

---

## SaaS Architecture Decision Tree

```
How many tenants?
│
├── < 100 (B2B enterprise)
│   └── Schema-per-tenant or DB-per-tenant
│       (strong isolation, compliance friendly)
│
├── 100 - 10,000 (B2B mid-market)
│   └── Shared DB with tenant_id column + RLS
│       (good balance of isolation and simplicity)
│
└── 10,000+ (B2C or PLG SaaS)
    └── Shared DB with tenant_id
        (simplest, scale horizontally)
```

## SaaS Stack Blueprint (Next.js)

```
Auth:       Clerk (orgs) or Supabase Auth
Database:   PostgreSQL (Supabase/Neon) + Prisma/Drizzle
Payments:   Stripe (subscriptions + webhooks)
Email:      Resend (transactional) + React Email (templates)
Analytics:  PostHog or Mixpanel
Flags:      Vercel Feature Flags or LaunchDarkly
Hosting:    Vercel (frontend) + Supabase (backend)
Monitoring: Sentry (errors) + Axiom (logs)
```

## Core SaaS Pages

| Page | Route | Purpose |
|------|-------|---------|
| Landing | `/` | Convert visitors to signups |
| Pricing | `/pricing` | Plan comparison, CTA |
| Signup | `/signup` | Account creation |
| Onboarding | `/onboarding` | First-value activation |
| Dashboard | `/dashboard` | Main app interface |
| Settings | `/settings` | Account, billing, team |
| Admin | `/admin` | (optional) Internal admin panel |

## Onboarding Checklist Pattern

```typescript
// Track user activation steps
const onboardingSteps = [
  { id: 'profile', label: 'Complete profile', completed: false },
  { id: 'first-project', label: 'Create first project', completed: false },
  { id: 'invite-team', label: 'Invite a team member', completed: false },
  { id: 'integration', label: 'Connect an integration', completed: false },
];
// Show progress bar until all steps complete
// Then hide onboarding and show regular dashboard
```

## ⚠️ Core Principles

1. **Tenant isolation is non-negotiable** — never leak data between tenants
2. **Onboarding determines retention** — optimize for first-value-moment
3. **Billing is a state machine** — model all transitions explicitly
4. **Feature flags for safe rollouts** — never deploy features to all users at once
5. **Instrument everything** — you can't improve what you don't measure

---

## 🔗 Related Skills

| Skill | Use For |
|-------|---------|
| `@[skills/auth-patterns]` | Auth + RBAC for SaaS |
| `@[skills/billing-integration]` | Stripe subscriptions |
| `@[skills/database-design]` | Multi-tenant schema |
| `@[skills/email-patterns]` | Transactional email |
