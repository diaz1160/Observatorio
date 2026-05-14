# Observatorio Médico — Phase 1 Design Spec

**Date:** 2026-05-13
**Status:** Approved for implementation
**Author:** Andree Díaz + Claude Code

---

## 1. Scope

Phase 1: pipeline scaffolding + observability UI. No authentication (POC). No email sending (Phase 2).

Adds to REQUISITOS_v1:
- Global digest config (topics, subtopics, frequency, channel, language) — stored now, consumed in Phase 2
- Multilanguage UI: Spanish (default) and English via `next-intl`

---

## 2. Architecture

**Approach B — Separate worker scripts + Next.js UI**

Three processes:

| Process | Command | Responsibility |
|---|---|---|
| Web | `next dev` / `next start` | UI pages + API route handlers |
| Scheduler | `tsx src/scheduler.ts` | node-cron: spawns workers on schedule |
| Workers (on-demand) | `tsx src/workers/scout.ts` | Standalone: fetch sources → candidates |
| | `tsx src/workers/classify.ts` | Standalone: candidates → classifications |

Workers are spawned by the scheduler and by UI manual-trigger API routes. All three share `lib/db.ts`, `lib/llm.ts`, `lib/logger.ts`.

Default cron schedule:
- `0 6 * * *` → scout (daily 6am)
- `30 6 * * *` → classify (30min after scout)

---

## 3. Database Schema

All tables from REQUISITOS_v1 §6 plus one new table:

```sql
-- Sources monitored
sources (
  id              uuid pk,
  name            text not null,
  url             text not null,
  tier            int not null check (tier between 1 and 6),
  type            text not null check (type in ('rss','api','scrape')),
  bucket_hint     text check (bucket_hint in ('b','c','d','general')),
  language        text not null default 'en',
  config          jsonb not null default '{}',
  active          boolean not null default true,
  expected_yield  int,
  created_at      timestamptz default now(),
  updated_at      timestamptz default now()
);

-- Scout run records per source
source_runs (
  id                uuid pk,
  source_id         uuid references sources(id),
  started_at        timestamptz not null,
  finished_at       timestamptz,
  status            text not null check (status in ('ok','partial','error')),
  candidates_found  int default 0,
  candidates_new    int default 0,
  error_msg         text,
  context           jsonb default '{}'
);

-- Raw candidates discovered by scout
candidates (
  id              uuid pk,
  source_id       uuid references sources(id),
  source_run_id   uuid references source_runs(id),
  external_id     text not null,
  dedup_key       text,
  title           text not null,
  url             text not null,
  published_at    timestamptz,
  raw_text        text,
  raw_metadata    jsonb default '{}',
  fetched_at      timestamptz default now(),
  unique (source_id, external_id)
);

-- Classifications (versioned, never mutate)
classifications (
  id                  uuid pk,
  candidate_id        uuid references candidates(id),
  version             int not null default 1,
  in_scope            boolean not null,
  bucket              text check (bucket in ('b','c','d')),
  topic               text,
  subtopic            text,
  tier_assigned       int,
  language            text,
  raw_score           numeric(3,2),
  reason              text,
  needs_verification  boolean default false,
  llm_model           text,
  llm_cost_usd        numeric(8,5),
  manual_override     boolean default false,
  override_comment    text,
  classified_at       timestamptz default now(),
  unique (candidate_id, version)
);

-- LLM call audit
llm_calls (
  id            uuid pk,
  component     text,
  prompt_id     text,
  input         jsonb,
  output        jsonb,
  model         text,
  tokens_in     int,
  tokens_out    int,
  cost_usd      numeric(8,5),
  duration_ms   int,
  error         text,
  created_at    timestamptz default now()
);

-- Structured event log
audit_logs (
  id          bigserial pk,
  level       text,
  component   text,
  event       text,
  context     jsonb,
  created_at  timestamptz default now()
);

-- NEW: Global digest delivery config (single row, Andree-managed)
digest_config (
  id          uuid pk,
  buckets     text[]  not null default '{b,c,d}',
  subtopics   text[]  not null default '{}',    -- empty = all subtopics
  frequency   text    not null default 'weekly'
                check (frequency in ('daily','weekly','biweekly','monthly')),
  channel     text    not null default 'email'
                check (channel in ('email')),
  language    text    not null default 'es'
                check (language in ('es','en')),
  updated_at  timestamptz default now()
);
```

Valid `topic` values (classification.topic): `surgical_techniques`, `devices`, `pharmacology`, `postop_complications`, `regulation`, `clinic_movements`.

`digest_config` has zero effect on Phase 1 pipeline. Phase 2 digest generator reads it to filter and localize output.

---

## 4. File Structure

```
src/
├── app/                          # Next.js App Router
│   ├── layout.tsx
│   ├── page.tsx                  # redirects → /runs
│   ├── runs/page.tsx
│   ├── sources/page.tsx
│   ├── candidates/
│   │   ├── page.tsx
│   │   └── [id]/page.tsx
│   ├── metrics/page.tsx
│   ├── logs/page.tsx
│   ├── settings/page.tsx         # digest config (NEW)
│   └── api/
│       ├── trigger/
│       │   ├── scout/route.ts
│       │   └── classify/route.ts
│       └── config/route.ts       # GET/PUT digest_config
│
├── workers/
│   ├── scout.ts
│   └── classify.ts
│
├── scheduler.ts                  # node-cron process
│
├── lib/
│   ├── db.ts                     # Drizzle + postgres pool
│   ├── llm.ts                    # Anthropic SDK wrapper
│   └── logger.ts                 # pino → stdout + audit_logs
│
├── db/
│   ├── schema.ts                 # all Drizzle table definitions
│   └── migrations/
│
└── prompts/
    └── classifier-v1.md

messages/
├── es.json                       # Spanish UI strings
└── en.json                       # English UI strings

src/i18n/
├── routing.ts
└── request.ts

infrastructure/
└── docker-compose.yml            # PostgreSQL 16
```

---

## 5. Observability UI Pages

All pages: internal only, no auth, dark mode only, no animations.

### 5.1 Global Nav

Top bar across all pages. Items: Runs · Sources · Candidates · Metrics · Logs · Settings (gear icon, Lucide). Active item highlighted. Language toggle (globe icon, Lucide; ES/EN) and locale stored in cookie.

### 5.2 `/runs` — Scout run history

- Table: timestamp, source name, status badge, candidates_found, candidates_new, duration, error_msg (truncated, expand on click)
- Filters: source (dropdown), status (ok/partial/error), date range
- Actions: "Run Scout" button → `POST /api/trigger/scout`
- Last 100 runs shown; pagination or scroll for more
- Sticky header; skeleton loading on initial fetch

### 5.3 `/sources` — Source health

- Table: name, tier badge, type, last_run_at, success_rate (30d), avg_candidates_per_run, yield_pct (in-scope%), active toggle
- Filters: tier, active status
- Actions: "Force run" per row → `POST /api/trigger/scout?sourceId=X`
- Yield % color-coded (green ≥ 50%, amber 20–49%, red < 20%)

### 5.4 `/candidates` — Candidate queue

- Searchable, filterable table: title (link to detail), source, published_at, bucket badge, tier, in_scope indicator, classification status
- Filters: source, bucket (b/c/d), in_scope (true/false/unclassified), tier, date range, language
- Virtual scroll — must handle 10k+ rows without pagination lag
- Click row → `/candidates/[id]`

### 5.5 `/candidates/[id]` — Detail + manual override

- Header: title, source, published_at, source URL link
- Raw text block (scrollable, max 400px height)
- Raw metadata JSON (collapsible)
- LLM classification card: in_scope, bucket, topic, subtopic, tier_assigned, raw_score, reason, model, cost_usd
- Override panel:
  - Bucket select (b/c/d/discard)
  - In-scope toggle
  - Tier select (1–6)
  - Comment textarea
  - "Save override" → `POST /api/candidates/[id]/override`
  - Override history (previous versions listed)
- "Re-classify" button → calls `POST /api/trigger/classify?candidateId=X` for immediate single-candidate re-classification

### 5.6 `/metrics` — Aggregates

- KPI row: candidates/day (30d avg), classified/day, in-scope rate, LLM cost/day, cost/candidate, monthly projection
- Bucket distribution bar (b/c/d) for in-scope candidates
- Candidates/day line chart (30 days) — line chart, no fill, minimal grid
- Top 10 sources by yield; top 10 by volume
- raw_score distribution histogram (10 buckets)
- All charts: accessible colors, legend, tooltip on hover/focus, no color-only meaning

### 5.7 `/logs` — Structured log viewer

- Last 1000 audit_log events
- Filters: level (debug/info/warn/error), component (scout/classify/llm/ui)
- Monospace display; level color badge (info=blue, warn=amber, error=red)
- Auto-refresh toggle (every 30s)

### 5.8 `/settings` — Digest config (NEW)

Single-page form backed by `digest_config` table:

**Buckets:** multi-select toggle buttons — Defensa competitiva (b) · Oportunidad revenue (c) · Riesgo & alertas (d)

**Subtopics:** multi-select chip group — `surgical_techniques` · `devices` · `pharmacology` · `postop_complications` · `regulation` · `clinic_movements`. Empty selection = all subtopics included.

**Frequency:** dropdown — Daily · Weekly · Bi-weekly · Monthly

**Channel:** dropdown — Email (only option in Phase 1)

**Language:** dropdown — Español · English (affects both digest delivery and UI locale)

**Save:** `PUT /api/config` → upserts single `digest_config` row. Shows success toast. No confirmation dialog (non-destructive).

---

## 6. Worker Behavior

### 6.1 Scout (`src/workers/scout.ts`)

1. Load all active sources from DB
2. For each source (parallel, max 5 concurrent):
   - Dispatch by type: RSS → `rss-parser`, API → `undici` fetch, scrape → `cheerio`
   - Normalize each item to `candidate` shape
   - Insert with `ON CONFLICT (source_id, external_id) DO NOTHING`
   - Insert `source_run` record at completion (status: ok/partial/error, counts, duration, error_msg)
3. Per-source failure is isolated; other sources continue
4. Retry logic: 3 attempts with exponential backoff per source
5. All events logged via `lib/logger.ts`

### 6.2 Classifier (`src/workers/classify.ts`)

1. `SELECT ... FOR UPDATE SKIP LOCKED` — unclassified candidates (no classification row, or `classification_error` state)
2. For each candidate:
   - Build prompt from `prompts/classifier-v1.md` + candidate data
   - Call `lib/llm.ts` → Claude Haiku 4.5 default; escalate to Sonnet 4.6 if `raw_score < 0.6`
   - Validate JSON output with Zod
   - Insert into `classifications` (version incremented if re-classifying)
3. On parse failure: retry up to 2 times; mark `classification_error` after
4. Budget guard: if daily cost_usd > €45, pause and alert via log (no email in Phase 1)

### 6.3 LLM wrapper (`lib/llm.ts`)

- Builds prompt from versioned template
- Calls Anthropic SDK with timeout (30s), exponential backoff (3 retries)
- Validates output with Zod schema
- Logs to `llm_calls` (input, output, model, tokens_in, tokens_out, cost_usd, duration_ms, error)
- Returns typed result; never throws uncaught exceptions
- Never called directly outside this module

---

## 7. Design System (UI)

Source: UI/UX Pro Max skill, query: "medical intelligence admin dashboard internal tool dark dense data"

### 7.1 Style

Data-Dense Dashboard + Dark Mode OLED. No light mode in Phase 1.

### 7.2 Color Tokens

| Token | Value | Use |
|---|---|---|
| `bg-base` | `#0d1117` | Page background |
| `bg-surface` | `#161b22` | Cards, table header |
| `border` | `#30363d` | All borders |
| `text-primary` | `#f0f6fc` | Headings, important values |
| `text-secondary` | `#c9d1d9` | Table cells, body |
| `text-muted` | `#8b949e` | Labels, column headers |
| `interactive` | `#58a6ff` | Links, active state, focus ring |
| `status-ok` | `#3fb950` | ok, in-scope, success |
| `status-warn` | `#d29922` | partial, warning |
| `status-error` | `#f85149` | error, out-of-scope |
| `accent-settings` | `#d2a8ff` | Settings page accent |

### 7.3 Typography

- **Heading / data / monospace:** Fira Code (400, 500, 600, 700)
- **Body / labels / table cells:** Fira Sans (300, 400, 500, 600)
- **Scale:** 11px · 12px · 13px · 14px · 16px · 20px · 24px
- **Table row height:** 36px · **Card padding:** 12px · **Grid gap:** 8px
- **Numbers:** `font-variant-numeric: tabular-nums` on all counts, costs, scores

### 7.4 Component Rules

- **Status badges:** always icon + color + text — never color alone (WCAG)
- **Icons:** Lucide SVG, 14–16px, stroke-width 1.5 — no emojis
- **Focus ring:** 2px solid `#58a6ff`, offset 2px — visible on all interactive elements
- **Min touch target:** 44×44px on all buttons (even on desktop)
- **Tables:** sticky header, row hover highlight (`bg-surface`), sortable columns with `aria-sort`
- **Empty states:** every table has a "no data" message + suggested action
- **Loading:** skeleton shimmer on initial table load; no spinners
- **Virtual scroll:** `/candidates` table uses `@tanstack/react-virtual` (windowed rendering)
- **Animations:** none — per REQUISITOS_v1 ("sin animaciones")
- **Error states:** icon + message + retry button — never silent failures

### 7.5 Internationalisation

- Package: `next-intl`
- Locales: `es` (default), `en`
- Detection: cookie-based (`NEXT_LOCALE`); no URL locale prefix
- Toggle: globe icon in top-right nav; switches locale + saves cookie
- Translation scope: all UI chrome, labels, status text, empty states, error messages
- Raw data (candidate titles, LLM `reason` text): displayed as-is in source language
- `digest_config.language` (`es`|`en`): stored for Phase 2 email delivery localization

---

## 8. API Routes

| Method | Path | Action |
|---|---|---|
| `POST` | `/api/trigger/scout` | Spawns scout worker; optionally `?sourceId=X` for single source |
| `POST` | `/api/trigger/classify` | Spawns classifier worker; optionally `?candidateId=X` for single candidate |
| `GET` | `/api/config` | Returns current `digest_config` row |
| `PUT` | `/api/config` | Upserts `digest_config` row |
| `POST` | `/api/candidates/[id]/override` | Inserts new `classifications` version with `manual_override=true` |

---

## 9. Non-functional Requirements (unchanged from REQUISITOS_v1)

- **Idempotence:** re-running scout never duplicates candidates; re-running classifier never duplicates classifications
- **Resilience:** per-source failure isolation; LLM retries with exponential backoff
- **LLM budget:** ≤ €50/month Phase 1; daily alert log if approaching €45
- **UI performance:** any page < 1s at 10k candidates in DB
- **Logging:** all events as structured JSON (pino) → stdout + `audit_logs` table

---

## 10. Out of Scope for Phase 1

- Authentication / authorization (added in Phase 4)
- Email sending / digest delivery (Phase 2)
- Subscriber management (Phase 2)
- Cross-verification agent / Verifier (Phase 3)
- Summarizer / hallucination guard (Phase 3)
- `digest_config` actively filtering pipeline behavior (Phase 2+)

---

## 11. Phase 1 Exit Criteria (from REQUISITOS_v1 §4.4)

1. 7 consecutive days scouts run without unrecoverable errors
2. ≥ 30 active sources across ≥ 4 tiers
3. ≥ 85% of candidates classified without error on first attempt
4. UI allows selecting 5–7 publishable candidates in < 15 minutes
5. ≥ 50 manual overrides made and incorporated into classifier prompt
6. Bucket distribution (in-scope): b ≈ 35%, c ≈ 35%, d ≈ 30%
