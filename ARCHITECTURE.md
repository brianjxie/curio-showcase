# Curio — Architecture

This doc covers shapes, choices, and tradeoffs encountered when designing the system architecture.

## Top-level shape

```
                      iOS app + iOS Share Extension      Web app
                              (SwiftUI)                   (React/Vite)
                                  │                            │
                                  └────────────┬───────────────┘
                                               │ HTTPS, JWT-bearer
                                               ▼
                                ┌──────────────────────────────┐
                                │   FastAPI (Render web svc)   │
                                │  ─────────────────────────   │
                                │   /api/*  /auth/*            │
                                │                              │
                                │   curioApp/api/*             │  endpoints
                                │   curioApp/agent/*           │  Claude calls
                                │   curioApp/fetchers/*        │  OG / TMDB / OL / Last.fm / Maps
                                │   curioApp/services/*        │  scoring, dedup, summaries
                                │   curioApp/jobs.py           │  ARQ dispatcher (inline in dev)
                                └─────────┬────────────────────┘
                                          │
                          ┌───────────────┼─────────────────┐
                          ▼               ▼                 ▼
                  PostgreSQL         Redis              Vercel Blob
                 (Neon, prod)       (ARQ queue,        (image CDN,
                 SQLite (dev)        prod only)        proxied at save)

                                          ▲
                                          │  same code, separate process
                            ┌─────────────┴───────────────┐
                            │  ARQ worker (Render worker) │
                            │  curioApp/worker.py          │
                            │  taste scoring, summaries,   │
                            │  push, imports, emails       │
                            └─────────────────────────────┘
```

## Hot paths

### Save flow

The single most important path — every share-extension tap and every paste-in-web hits this.

```
[iOS Share Ext] ─┐
                 ├─→ POST /api/items/extract  (URL only)
[Web paste]   ──┘            │
                             ▼
              fetchers chain by URL pattern
              (platform.py: Spotify/Apple Music/Letterboxd/...)
                             │
                fallback ▶  generic Open Graph fetch
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
           TMDB          Open Library    Last.fm /
        (movies/TV)      (books, with    Maps APIs
                       work→edition fix)  (places)
                             │
                             ▼
              canonical lookup (services/canonical.py)
              dedup against existing canonical row
                             │
                             ▼
              return ExtractCandidate(s) → user picks → POST /api/items/confirm
                             │
                             ▼
              persist SavedItem / Place
                             │
                             ▼
              enqueue("score_item", item_id)  ← ARQ
                             │
                             ▼
              return 200 to client (<300ms target)
```

Key choices:

- **Canonical-first storage.** Every saved item points at a canonical row (`CanonicalContent` for media, `Place` for venues). Two users saving the same restaurant share one `Place`; their `SavedItem` rows differ. Taste scoring runs once per canonical row, not per save.
- **Fetcher chain is deterministic.** Platform-specific fetchers run before generic OG. Spotify URLs never fall through to OG, even if Spotify temporarily returns broken metadata.
- **Image proxy at save time.** When extract returns an image URL, the backend proxies it through Vercel Blob and stores the CDN URL. iOS and web never re-fetch from origin (avoids hot-linking issues, locks images against later origin churn, normalizes formats — HEIC/HEIF/JPEG/PNG).
- **Save returns fast; scoring is async.** The ARQ enqueue is non-blocking. The user sees the saved item immediately; the taste-score donor row, push notifications, and downstream wraps update over the next few seconds.

### Feed

```
GET /api/feed?type=...&cursor=...
        │
        ▼
build query joining SavedItem + Place + User + Likes + Comments
        │
        ▼
filter by: follows ∪ own; status='curated'; not muted/hidden
        │
        ▼
order by curated_at DESC (NOT added_at — these diverge)
        │
        ▼
paginate with cursor (id, curated_at) tuple
        │
        ▼
serialize FeedItem rows in a single pass
(prevents N+1 — caller-friendly serializer)
```

The "order by curated_at, not added_at" line in the recent commit log is a real bug fix: imports backdate `added_at` to the original save date in Goodreads/Letterboxd, but `curated_at` is when the user actually moved the item from imports to feed. Sorting by added_at sent imports to the bottom of the feed permanently.

### Scoring (background)

```
ARQ worker dequeues "score_item"
        │
        ▼
load canonical row + user location (city, country)
        │
        ▼
build location-aware system prompt:
   "provenance: how culturally distant is this from {user_location}?"
        │
        ▼
client.messages.create(
  model="claude-haiku-4-5-20251001",
  tools=[TASTE_TOOL],
  tool_choice={"type":"tool","name":"score_taste"},  ← forced
)
        │
        ▼
extract tool_use input → {acclimation, velocity, curiosity, provenance, commitment}
        │
        ▼
clamp 0..10, persist as JSON on canonical row
        │
        ▼
trigger downstream:
   - re-aggregate user's pentagon
   - if dimension shifted materially: enqueue summary regen
   - notify followers if `monthly_wrap` is enabled
```

The forced-tool-use pattern makes malformed output impossible at the API boundary — the model **cannot** return text. If it would have refused, `stop_reason == "refusal"` is observed and logged; otherwise the tool call's `input` is guaranteed-valid against the schema.

## Data model highlights

A few tables worth calling out:

- **`canonical_content`** — one row per unique book / movie / album. Carries title, year, director/author/artist, image URL, and the 5-dim `taste_scores` JSON. `SavedItem`s join here.
- **`places`** — one row per venue (Google Place ID is the unique key when available; geocoded address is the fallback). Carries the rich `neighborhood` string ("East Village, New York, NY") used by the feed and the iOS text-poster placeholder.
- **`users`** — has `taste_summary` (cached editorial paragraph), `taste_summary_dims` (JSON snapshot of the dimension vector that produced the summary), so we only regenerate the LLM call when dimensions move.
- **`monthly_wraps`** — one row per user per period. Carries both `wrap_summary` (legacy flat) and `wrap_sections` (structured JSON). Persisted so re-opening the wrap card never re-bills the LLM.
- **`notifications`** — denormalized; serialized inside the txn before commit (commit `2e56d72`) to avoid N+1 on GET.
- **`likes`, `comments`, `follows`, `mutes`, `hides`** — standard social graph tables. Mutes are bidirectional in feed filtering.

## Auth

JWT with type and purpose claims. Three token kinds, distinguished by `type` and `purpose` claims:

- **Access token** — `{"type":"access", ...}`. Standard bearer.
- **Reset token** — `{"type":"access","purpose":"reset", ...}`. Single-use, short TTL. `decode_access_token` rejects tokens with any `purpose` claim, so a leaked reset token can't be used as an access token.
- **Approval token** — `{"type":"access","purpose":"approval", ...}`. Used for the email-link approval flow on test signups.


## Security checklist applied to every endpoint

Every endpoint walks through:

1. Rate limit declared (`@limiter.limit(...)`) — auth at 5–10/min, AI-triggering at 20/hour, default 60/hour
2. List inputs capped (`Field(max_length=N)`) — never accept unbounded lists
3. Enum-like fields validated with `Literal[...]`, not `str`
4. SSRF guard before any user-URL fetch (`_is_safe_url`), re-validated after redirects
5. `Request` as first param when `@limiter.limit` is used (slowapi requirement)
6. JWT type/purpose claim distinguished
7. Email fields use `EmailStr`, not `str`
8. Edge functions returning HTML carry `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, narrow CSP
9. DB pools bounded (10/20/30s) — Postgres pre-ping always on

## Vercel routing

The frontend lives behind two proxy rules:

```
/api/:path*    →  https://api.trycurioapp.com/api/:path*
/auth/:path*   →  https://api.trycurioapp.com/auth/:path*
```

Plus middleware for header injection (geo) on `/api/*` and `/auth/*`, and OG-bot rewrites for `/item/*` and `/u/*` so unfurls in iMessage / Slack / etc. get rich previews.

The "rewrite rules can silently shadow each other" rule (CLAUDE.md, Vercel Routing Gotchas) was named after a 24-hour login outage in March 2026 where a redirect on `/auth/*` was eaten by the `/api/:path*` rule above it.

## Background jobs

ARQ on Redis. Separate Render worker process. Job names:

- `score_item(item_id)` — taste scoring, the busiest job.
- `regenerate_taste_summary(user_id)` — only when dimensions shift materially.
- `generate_monthly_wrap(user_id, period)` — first request per month; cached after.
- `import_goodreads(user_id, csv_data)` / `import_letterboxd` / `import_spotify` — large payloads stored on the `ImportJob` row, not passed as job args.
- `send_push(user_id, payload)` — APNs delivery.
- `send_email(template, recipient, ctx)` — SMTP via Resend.

In dev (no Redis), `enqueue()` falls back to `await job_fn(...)` inline. Same code path, no mocking needed.

## What's deliberately *not* in the architecture

- No microservices. One FastAPI app, one worker process. Splitting the worker out is a 1-file change if traffic ever demands it.
- No Kafka/Kinesis. ARQ on Redis handles the load; the queue depth never exceeds a few hundred.
- No vector DB. Recommendation similarity is computed over the 5-dim taste vector with curated-2x weighting; it's a tiny dot product per candidate, no embeddings store needed.
- No GraphQL. The clients consume well-shaped REST responses; the iOS/web parity rule keeps schemas in sync.
- No feature flags. The codebase changes when the product changes; no half-enabled rollout machinery.
