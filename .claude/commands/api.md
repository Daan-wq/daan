---
auto_execution_mode: 0
description: API-first development workflow. Schema-first design, database setup, auth middleware, rate limiting, documentatie en test generatie.
---

# /api — API Development Workflow

Schema-first API development: van requirements tot gedocumenteerde, geteste API.

---

## Phase 1 – Requirements & Design

### Step 1.1 — API Requirements Gathering

- **Socratic Gate:** Stel de volgende vragen als ze niet beantwoord zijn:
  1. Wat voor data/resources beheert de API?
  2. Wie zijn de consumers? (frontend, mobile, third-party)
  3. Auth vereisten? (public, API key, JWT, OAuth)
  4. Verwacht verkeer? (laag/medium/hoog)
  5. Realtime nodig? (webhooks, SSE, WebSocket)
- **Output:** `api_requirements.md`

### Step 1.2 — API Style Selectie

**Skill:** `api-patterns`

| Context | Aanbeveling |
|---|---|
| TypeScript monorepo (frontend + backend) | tRPC |
| Public API / third-party consumers | REST + OpenAPI |
| Complex relaties, flexibele queries | GraphQL |
| Simple CRUD, snel bouwen | REST |

### Step 1.3 — Schema-First Design

- **REST:** Schrijf OpenAPI spec (`openapi.yaml`) vóór implementatie
- **tRPC:** Definieer router types vóór implementatie
- **GraphQL:** Schrijf schema (`schema.graphql`) vóór implementatie
- **Output:** API contract document

---

## Phase 2 – Database Setup

**Skills:** `database-design`, `prisma-expert`, `supabase-patterns`

### Step 2.1 — Database Selectie

| Context | Aanbeveling |
|---|---|
| Simple app, local dev | SQLite (Turso voor productie) |
| SaaS, relational data | PostgreSQL (Supabase/Neon) |
| Document store | MongoDB (alleen als echt nodig) |
| Key-value / cache | Redis (Upstash) |

### Step 2.2 — Schema Design & Migration

- Ontwerp schema op basis van API resources
- Schrijf migratie (Prisma migrate of Supabase migration)
- Genereer types

---

## Phase 3 – API Implementatie

**Skills:** `nodejs-best-practices`, `api-patterns`, `typescript-expert`

### Step 3.1 — Project Scaffolding

- **Framework keuze:**
  - Next.js App Router → `app/api/` route handlers
  - Hono → Edge-ready, lightweight
  - Fastify → High performance Node.js
  - Express → Legacy/compatibility
- **Setup:** Project init, dependencies, tsconfig

### Step 3.2 — Route Implementatie

Per resource:
1. **CRUD endpoints:** GET (list), GET (detail), POST, PATCH, DELETE
2. **Input validation:** Zod schemas
3. **Error handling:** Gestandaardiseerde error responses
4. **Pagination:** Cursor-based of offset-based

### Step 3.3 — Auth Middleware

**Skill:** `auth-patterns`

- JWT verificatie middleware
- API key validatie (voor third-party access)
- Role/permission checks per endpoint
- Rate limiting per user/key

### Step 3.4 — Business Logic

- Service layer (gescheiden van route handlers)
- Database queries via ORM
- Input sanitization
- Audit logging voor sensitive operations

---

## Phase 4 – Security & Protection

**Skills:** `vulnerability-scanner`, `api-patterns`

### Step 4.1 — Security Checklist

- [ ] Input validation op ALLE endpoints (Zod)
- [ ] SQL injection preventie (ORM parameterized queries)
- [ ] Rate limiting (per IP + per user)
- [ ] CORS configuratie (specifieke origins)
- [ ] Helmet/security headers
- [ ] No sensitive data in error responses
- [ ] Auth op alle niet-publieke endpoints

### Step 4.2 — Rate Limiting

```typescript
// Voorbeeld: sliding window rate limiter
const rateLimiter = {
  window: '1m',    // 1 minuut window
  max: 60,         // 60 requests per window
  keyBy: 'ip',     // of 'api-key' of 'user-id'
};
```

---

## Phase 5 – Testing

**Skills:** `testing-patterns`, `webapp-testing`

### Step 5.1 — Test Generatie

Per endpoint:
1. **Happy path** — Valid request → expected response
2. **Validation** — Invalid input → 400 error
3. **Auth** — Unauthorized → 401, forbidden → 403
4. **Not found** — Missing resource → 404
5. **Edge cases** — Empty arrays, max pagination, concurrent requests

### Step 5.2 — Test Execution

```bash
npm test                    # Unit + integration tests
npm run test:e2e            # E2E API tests
```

---

## Phase 6 – Documentation

### Step 6.1 — API Documentatie

- **REST:** OpenAPI spec → Swagger UI of Scalar
- **tRPC:** Auto-generated types (geen extra docs nodig)
- **GraphQL:** Schema introspection → GraphQL Playground
- **Output:** Hosted API docs pagina

### Step 6.2 — Developer Guide

- Getting started (auth, base URL, rate limits)
- Code voorbeelden per endpoint
- Error codes reference
- Changelog

---

## Phase 7 – Verificatie

Activeer `verifier` agent:

| Test | Verwacht |
|---|---|
| Alle endpoints bereikbaar | 200/201 responses |
| Auth werkt correct | 401 zonder token, 200 met token |
| Rate limiting actief | 429 na limiet |
| Validatie werkt | 400 bij ongeldige input |
| Docs beschikbaar | Swagger/Scalar pagina laadt |
| Tests slagen | 100% pass rate |

---

## Referenties

| Bestand | Rol |
|---|---|
| `.claude/skills/api-patterns/` | API design patterns |
| `.claude/skills/auth-patterns/` | Auth middleware |
| `.claude/skills/database-design/` | Schema design |
| `.claude/skills/testing-patterns/` | Test strategie |
| `.claude/agents/verifier.md` | Quality gate |
