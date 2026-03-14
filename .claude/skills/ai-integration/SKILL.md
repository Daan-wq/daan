---
name: ai-integration
description: AI/LLM integration patterns. OpenAI, Anthropic, streaming, RAG, embeddings, vector search. Use when adding AI features to applications.
allowed-tools: Read, Write, Edit, Glob, Grep
---

# AI Integration Patterns

> Patterns for integrating LLMs and AI capabilities into applications.
> **Focus on user experience, cost control, and reliability.**

---

## 🎯 Selective Reading Rule

| File | Description | When to Read |
|------|-------------|--------------|
| `provider-selection.md` | OpenAI vs Anthropic vs local models | Choosing AI provider |
| `streaming.md` | SSE streaming, Vercel AI SDK, React patterns | Streaming responses |
| `rag.md` | Retrieval-Augmented Generation, chunking, search | Knowledge-based AI |
| `embeddings.md` | Text embeddings, similarity search, vector DBs | Semantic search |
| `prompt-engineering.md` | System prompts, few-shot, chain-of-thought | Prompt design |
| `cost-control.md` | Token budgets, caching, model routing | Cost optimization |

---

## Integration Decision Tree

```
What AI feature are you building?
│
├── Chat / conversational UI
│   └── Vercel AI SDK + streaming
│       ├── Simple → useChat() hook
│       └── Complex → custom StreamableUI
│
├── Knowledge base / Q&A
│   └── RAG pipeline
│       ├── Embeddings → pgvector (Supabase) or Pinecone
│       ├── Chunking → RecursiveCharacterTextSplitter
│       └── Search → cosine similarity + reranking
│
├── Content generation
│   └── Server-side API call
│       ├── Short content → fast model, low tokens
│       └── Long/complex → reasoning model, higher budget
│
├── Classification / extraction
│   └── Structured output (JSON mode)
│       └── Zod schema validation
│
└── Image generation / vision
    └── DALL-E, Midjourney API, or vision models
```

## Vercel AI SDK Setup (Recommended)

```typescript
// app/api/chat/route.ts
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: 'You are a helpful assistant.',
    messages,
  });

  return result.toDataStreamResponse();
}
```

```typescript
// components/Chat.tsx
'use client';
import { useChat } from '@ai-sdk/react';

export function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();
  // ... render UI
}
```

## RAG Pipeline Overview

```
1. Ingestion (offline)
   ├── Load documents (PDF, MD, HTML)
   ├── Chunk into segments (500-1000 tokens)
   ├── Generate embeddings per chunk
   └── Store in vector database

2. Query (runtime)
   ├── Embed user query
   ├── Search vector DB (top-k similar chunks)
   ├── (Optional) Rerank results
   ├── Inject chunks into system prompt
   └── Generate response with context
```

## ⚠️ Core Principles

1. **Stream everything** — never make users wait for full responses
2. **Cache aggressively** — same prompt → same response (when deterministic)
3. **Set token budgets** — prevent runaway costs with maxTokens
4. **Validate AI output** — never trust unstructured LLM output for critical logic
5. **Graceful degradation** — handle API failures, rate limits, timeouts
6. **User control** — let users regenerate, edit, or reject AI output

## Anti-Patterns

❌ Calling AI APIs from the client (exposes API keys)
❌ Not streaming (users stare at loading spinners)
❌ Trusting AI output without validation for structured data
❌ No rate limiting on AI endpoints (cost explosion)
❌ Embedding entire documents instead of chunking

---

## 🔗 Related Skills

| Skill | Use For |
|-------|---------|
| `@[skills/api-patterns]` | API route design for AI endpoints |
| `@[skills/supabase-patterns]` | pgvector for embeddings |
| `@[skills/typescript-expert]` | Zod schema for structured output |
