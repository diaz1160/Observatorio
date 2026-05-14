# Observatorio Médico

Medical intelligence system that monitors clinical sources daily, classifies findings via LLM, and delivers a curated weekly digest to hair transplant surgeons. See full requirements in `specifications/REQUISITOS_v1.md`.

## Project phase

Currently in Phase 1: pipeline scaffolding (scout → classify → observability UI). Nothing is built yet beyond the Next.js bootstrap.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5, Node 20+ |
| UI | React 19, Tailwind CSS v4 |
| ORM | Drizzle ORM + drizzle-kit |
| Database | PostgreSQL 16 |
| Validation | Zod v4 |
| LLM | `@anthropic-ai/sdk` — Haiku 4.5 default, Sonnet 4.6 for ambiguous cases |
| HTTP | `undici` / native fetch |
| Logging | `pino` |
| RSS | `rss-parser` |
| HTML parsing | `cheerio` |
| Scheduler | `node-cron` |

## Commands

```bash
pnpm dev          # start dev server
pnpm build        # production build
pnpm lint         # eslint
pnpm dlx drizzle-kit generate   # generate migrations
pnpm dlx drizzle-kit migrate    # apply migrations
```

Docker Compose for local Postgres is in `infrastructure/docker-compose.yml`.

## Architecture

```
Scout (cron) → candidates table → Classifier (Claude Haiku) → classifications table
                                                                        ↓
                              Next.js UI: /runs /sources /candidates /metrics /logs
```

All LLM calls are routed through `lib/llm.ts` — never call `@anthropic-ai/sdk` directly outside that module. The function builds prompts from versioned templates in `prompts/`, validates output with Zod, logs cost/duration in `llm_calls`, and retries with exponential backoff.

## Database schema

Tables: `sources`, `source_runs`, `candidates`, `classifications`, `llm_calls`, `audit_logs`. Full DDL in `specifications/REQUISITOS_v1.md` §6. Use `uuid` PKs. Deduplication is on `(source_id, external_id)`. Classifications are versioned — never mutate, always insert a new version.

## Editorial rules (hardcoded in classifier prompt)

Every candidate must map to one of three buckets or it is discarded:
- **(b) Competitive defense** — what top clinics/KOLs are doing
- **(c) Revenue opportunity** — techniques or devices to adopt in 6-12 months
- **(d) Risk & alerts** — complications, device withdrawals, regulatory warnings, retractions

Tier 1-3 sources are publishable directly. Tier 4-5 require cross-verification. Tier 6 (social) is radar only, never published.

## Observability UI

Internal tool for the founder only, protected with basic auth. Dense tables, no animations. Pages: `/runs`, `/sources`, `/candidates`, `/candidates/[id]` (with manual override), `/metrics`, `/logs`.

## Key constraints

- LLM budget ≤ €50/month in Phase 1 (~200 candidates/day via Haiku)
- UI response time < 1 s at 10 k candidates
- Re-executing scout must never duplicate candidates (`ON CONFLICT DO NOTHING` on `external_id`)
- Re-executing classifier must never duplicate classifications (versioned insert)
- If a source fails, the rest continue (per-source error isolation)

---

## Skills

@.agents/skills/next-best-practices/SKILL.md
@.agents/skills/next-cache-components/SKILL.md
@.agents/skills/react-best-practices/SKILL.md
@.agents/skills/composition-patterns/SKILL.md
@.agents/skills/drizzle/SKILL.md
@.agents/skills/zod/SKILL.md
@.agents/skills/typescript-advanced-types/SKILL.md
@.agents/skills/tailwind-css-patterns/SKILL.md
@.agents/skills/nodejs-backend-patterns/SKILL.md
@.agents/skills/nodejs-best-practices/SKILL.md
@.agents/skills/frontend-design/SKILL.md
@.agents/skills/accessibility/SKILL.md
@.agents/skills/seo/SKILL.md
