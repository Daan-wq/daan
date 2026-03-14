---
name: auth-patterns
description: Authentication & authorization patterns. Clerk, NextAuth, Supabase Auth, RBAC, MFA, session management. Use when implementing login, signup, role-based access, or API auth.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Auth Patterns

> Authentication & authorization decision-making for 2025.
> **Choose the right auth strategy for the context, don't default.**

---

## 🎯 Selective Reading Rule

**Read ONLY files relevant to the request!**

| File | Description | When to Read |
|------|-------------|--------------|
| `provider-selection.md` | Clerk vs NextAuth vs Supabase Auth vs custom | Choosing auth provider |
| `session-management.md` | JWT vs session cookies, token refresh | Session strategy |
| `rbac.md` | Role-based access, permissions, policies | Authorization design |
| `mfa.md` | Multi-factor auth, TOTP, passkeys | Security hardening |
| `oauth.md` | Social login, OAuth 2.0 flows | Third-party login |
| `api-auth.md` | API keys, bearer tokens, webhook verification | API protection |

---

## Provider Decision Tree

```
What type of project?
│
├── SaaS with teams/orgs
│   └── Clerk (best org management) or Supabase Auth + custom RBAC
│
├── Simple web app (Next.js)
│   ├── Budget matters → NextAuth.js (free, self-hosted)
│   └── Speed matters → Clerk or Supabase Auth
│
├── Mobile app
│   └── Supabase Auth (good React Native SDK) or Firebase Auth
│
├── API-only backend
│   └── Custom JWT + refresh tokens or API keys
│
└── Existing Supabase project
    └── Supabase Auth (native RLS integration)
```

## ⚠️ Core Principles

1. **Never store passwords in plain text** — bcrypt/argon2 minimum
2. **Always use HTTPS** in production
3. **Token rotation** — access tokens short-lived (15min), refresh tokens longer (7d)
4. **CSRF protection** — SameSite cookies or CSRF tokens
5. **Rate limit auth endpoints** — prevent brute force
6. **Audit logging** — log all auth events (login, logout, password change, role change)

## Anti-Patterns

❌ Rolling your own auth when a provider suffices
❌ Storing JWTs in localStorage (XSS vulnerable)
❌ Long-lived access tokens without refresh
❌ Checking permissions client-side only
❌ Hardcoding roles instead of using a permission system

---

## 🔗 Related Skills

| Skill | Use For |
|-------|---------|
| `@[skills/api-patterns]` | API endpoint auth middleware |
| `@[skills/database-design]` | User/role schema design |
| `@[skills/supabase-patterns]` | Supabase Auth + RLS |
