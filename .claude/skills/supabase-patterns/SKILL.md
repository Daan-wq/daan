---
name: supabase-patterns
description: Supabase development patterns. Auth, RLS policies, Edge Functions, Realtime, Storage, database types generation. Use when building with Supabase.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Supabase Patterns

> Supabase-specific patterns for building production applications.
> **Leverage Supabase's strengths: RLS, Realtime, Edge Functions, Auth.**

---

## 🎯 Selective Reading Rule

| File | Description | When to Read |
|------|-------------|--------------|
| `auth.md` | Supabase Auth setup, providers, session handling | Auth implementation |
| `rls-policies.md` | Row Level Security patterns, common policies | Data access control |
| `edge-functions.md` | Deno Edge Functions, secrets, testing | Server-side logic |
| `realtime.md` | Channels, presence, broadcast, postgres changes | Live features |
| `storage.md` | File uploads, buckets, policies, transformations | File management |
| `types.md` | database.types.ts generation, type safety | TypeScript setup |
| `migrations.md` | Schema migrations via MCP or CLI | Database changes |

---

## Supabase Project Setup Checklist

```
1. Project Creation
   ├── Create via Supabase Dashboard or MCP
   ├── Note project URL + anon key
   └── Install: npm install @supabase/supabase-js

2. Client Setup
   ├── lib/supabase/client.ts (browser client)
   ├── lib/supabase/server.ts (server client - SSR)
   └── lib/supabase/middleware.ts (auth middleware)

3. Type Generation
   ├── npx supabase gen types typescript --project-id <id> > database.types.ts
   └── Re-run after every schema change

4. RLS Policies (CRITICAL)
   ├── Enable RLS on ALL tables
   ├── Write policies for SELECT, INSERT, UPDATE, DELETE
   └── Test policies in SQL editor before deploying

5. Auth
   ├── Configure providers in Dashboard
   ├── Set redirect URLs
   └── Implement auth middleware for SSR
```

## RLS Policy Patterns

```sql
-- Users can only read their own data
CREATE POLICY "Users read own data" ON profiles
  FOR SELECT USING (auth.uid() = user_id);

-- Users can only insert their own data
CREATE POLICY "Users insert own data" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Org members can read org data
CREATE POLICY "Org members read" ON projects
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM org_members
      WHERE org_members.org_id = projects.org_id
      AND org_members.user_id = auth.uid()
    )
  );

-- Public read access
CREATE POLICY "Public read" ON posts
  FOR SELECT USING (published = true);
```

## ⚠️ Core Principles

1. **RLS is mandatory** — never expose tables without policies
2. **Use server client for mutations** — browser client for reads only when possible
3. **Generate types after every migration** — keep TypeScript in sync
4. **Edge Functions for sensitive logic** — API keys, webhooks, third-party calls
5. **Use MCP for schema operations** — `apply_migration` tool for DDL changes
6. **Test RLS policies** — use `execute_sql` with different auth contexts

## Anti-Patterns

❌ Disabling RLS "temporarily" (it never gets re-enabled)
❌ Using service_role key on the client
❌ Not regenerating types after schema changes
❌ Storing secrets in Edge Function code (use Supabase Secrets)
❌ Complex business logic in RLS policies (use Edge Functions)

---

## 🔗 Related Skills

| Skill | Use For |
|-------|---------|
| `@[skills/auth-patterns]` | Auth strategy decisions |
| `@[skills/database-design]` | Schema design principles |
| `@[skills/api-patterns]` | API design for Edge Functions |
