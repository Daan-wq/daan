---
name: billing-integration
description: Payment & subscription integration. Stripe, Lemon Squeezy, pricing pages, webhooks, subscription lifecycle. Use when implementing payments, subscriptions, or billing UI.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Billing Integration

> Payment and subscription patterns for SaaS and e-commerce.
> **Stripe-first, but choose based on context.**

---

## 🎯 Selective Reading Rule

| File | Description | When to Read |
|------|-------------|--------------|
| `provider-selection.md` | Stripe vs Lemon Squeezy vs Paddle | Choosing payment provider |
| `stripe-setup.md` | Stripe SDK, Products, Prices, Checkout | Stripe implementation |
| `webhooks.md` | Webhook handling, verification, idempotency | Event processing |
| `subscription-lifecycle.md` | Create, upgrade, downgrade, cancel, pause | Subscription management |
| `pricing-page.md` | Pricing UI patterns, plan comparison | Building pricing page |
| `invoicing.md` | Invoice generation, tax handling | Billing admin |

---

## Provider Decision Tree

```
What are you selling?
│
├── SaaS subscriptions
│   ├── Global (tax complexity) → Lemon Squeezy or Paddle (MoR)
│   └── US/EU focused → Stripe (most flexible)
│
├── One-time payments
│   └── Stripe Checkout (simplest)
│
├── Marketplace / platform
│   └── Stripe Connect
│
└── Digital downloads
    └── Lemon Squeezy (built for this)
```

> **MoR = Merchant of Record** — handles tax, VAT, compliance for you.

## Stripe Integration Checklist

```
1. Setup
   ├── npm install stripe @stripe/stripe-js
   ├── STRIPE_SECRET_KEY in .env (server only)
   ├── NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY in .env
   └── stripe listen --forward-to localhost:3000/api/webhooks/stripe

2. Products & Prices
   ├── Create in Stripe Dashboard (recommended) OR via API
   ├── Store price IDs in config, NOT in database
   └── Use lookup_keys for flexibility

3. Checkout Flow
   ├── stripe.checkout.sessions.create() on server
   ├── Redirect to Stripe Checkout
   └── Handle success/cancel URLs

4. Webhooks (CRITICAL)
   ├── checkout.session.completed → provision access
   ├── customer.subscription.updated → sync plan changes
   ├── customer.subscription.deleted → revoke access
   ├── invoice.payment_failed → notify user
   └── ALWAYS verify webhook signature

5. Customer Portal
   └── stripe.billingPortal.sessions.create() → manage subscriptions
```

## ⚠️ Core Principles

1. **Webhooks are the source of truth** — never trust client-side payment confirmation
2. **Idempotency** — handle duplicate webhook events gracefully
3. **Test mode first** — use Stripe test keys during development
4. **Price IDs in config** — not hardcoded, not in database
5. **Always verify webhook signatures** — prevent spoofed events
6. **Handle edge cases** — failed payments, card updates, disputed charges

## Anti-Patterns

❌ Checking payment status client-side only
❌ Storing credit card details (use Stripe Elements)
❌ Ignoring webhook failures (use retry + dead letter queue)
❌ Hardcoding prices in code instead of using Stripe Products
❌ Not handling subscription state transitions

---

## 🔗 Related Skills

| Skill | Use For |
|-------|---------|
| `@[skills/auth-patterns]` | User auth tied to subscription |
| `@[skills/api-patterns]` | Webhook endpoint design |
| `@[skills/database-design]` | Subscription schema |
