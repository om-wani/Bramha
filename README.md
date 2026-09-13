# BramhaV2

A multi-tenant AI orchestration platform where a **C-Suite AI council** — eight executive personas (CEO, CTO, CMO, CFO, COO, CHRO, CSO, CDAO) — collaborate with a founder in a shared workspace. The council decides *for itself* who should respond, the conversation **branches like git** instead of scrolling forever, an **org memory** the agents actually cite, and **delegation** you can watch happen live.

## The four pillars

| Pillar | What it does |
|--------|--------------|
| **Selective council** | Deterministic relevance scoring wakes only the agents a message concerns. Ask a finance question → CFO + CEO answer, the other six stay silent and cost zero tokens. |
| **Branching DAG** | Fork off any message, explore an alternative, switch back. The original thread stays untouched. Branches are head pointers, not copies. |
| **Org memory / RAG** | Upload a PDF; minutes later an agent cites it with a source card. Hybrid retrieval (vector + lexical, reciprocal-rank fusion). |
| **Delegation** | An agent hands a sub-task to another mid-conversation; the result returns to the thread with a visible chain. |

## Stack

- **`apps/web`** — Next.js 14 (App Router), TanStack Query, dark-first Tailwind. SSE for realtime council streaming.
- **`apps/server`** — NestJS + Fastify. API, agent runtime (LangGraph turn graph), file ingestion — one process.
- **`packages/shared`** — Zod schemas, event types, error catalog, persona configs.
- **`packages/db`** — Drizzle schema, raw SQL migrations, `withTenant()` scoping.
- **`packages/agents`** — model router, persona configs, relevance scoring.
- **`packages/event-bus`** — in-process typed event bus (no Redis).

TypeScript strict throughout, pnpm workspaces + Turborepo.

- **Database:** PGlite (embedded Postgres + pgvector) locally — zero install. Managed Postgres (Neon / Supabase) when deployed. Same migration files both.
- **Search:** pgvector HNSW + tsvector GIN, fused with RRF.
- **LLM:** Anthropic (primary), OpenAI (fallback + embeddings). Optional OpenAI-compatible gateway (e.g. OpenRouter) for chat.

## Quick start

Requires **Node ≥ 20** and **pnpm ≥ 9**.

```bash
pnpm install
cp .env.example .env      # add your ANTHROPIC_API_KEY / OPENAI_API_KEY
pnpm dev                  # starts web (:3000) + server (:3001)
```

Leave `DATABASE_URL` unset to run against the embedded PGlite database — no local Postgres needed. Open http://localhost:3000.

Seed a demo workspace with pre-loaded data:

```bash
pnpm seed:demo
```

## Configuration

Copy `.env.example` to `.env`. Key variables:

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Primary LLM |
| `OPENAI_API_KEY` | Fallback LLM + embeddings |
| `SESSION_SECRET` | Session signing (32+ random chars) |
| `DATABASE_URL` | Managed Postgres; unset → embedded PGlite |
| `OPENAI_BASE_URL` / `OPENAI_CHAT_MODEL` | Optional OpenRouter (or other OpenAI-compatible) chat gateway |
| `SEARXNG_URL` | Optional self-hosted web search (else DuckDuckGo fallback) |
| `UPLOADS_DIR` | Local file storage path |

Run `pnpm check-env` to validate configuration.

## Scripts

| Command | Does |
|---------|------|
| `pnpm dev` | Run web + server in watch mode |
| `pnpm build` | Build all packages |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm e2e` | Playwright golden-path suite |
| `pnpm lint` / `pnpm typecheck` | Lint / typecheck all packages |
| `pnpm db:migrate` | Apply database migrations |
| `pnpm seed:demo` | Seed a demo account with sample data |

## Documentation

| Doc | Owns |
|-----|------|
| `docs/00_mvp_plan.md` | Scope, complexity budget, phases, exit gate |
| `docs/01_mvp_architecture.md` | Process topology, module layout, security, env |
| `docs/02_mvp_data_model.md` | Schema, DAG semantics, hybrid search SQL, migrations |
| `docs/03_mvp_agents.md` | Personas, relevance engine, turn graph, RAG, delegation |
| `docs/04_mvp_ui.md` | Routes, screens, realtime contract, demo narrative |
| `docs/DESIGN.md` | UI system — tokens, curvature, contrast, type, motion |

**Archive:** the full-platform codebase lives on branch `v0-full-platform`; its specs are in `docs/old/`.
