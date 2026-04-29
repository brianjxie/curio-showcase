# Curio

**Share what actually matters to you**
This is a social platform that lets you share what you actually experience in real life - restaurants, films, books, music, articles, exhibitions, places - to the people that matter the most to you. 

**Live:** [trycurioapp.com](https://trycurioapp.com) &middot; **iOS App Store:** [Curio — Share What You Love](https://apps.apple.com/app/curio-share-what-you-love/id6761380007)

<p align="center">
  <img src="screenshots/ios-collage.png" alt="Curio iOS — feed, profile, taste pentagon, save flow" width="100%">
</p>

---

## What is Curio and How is it Built

Curio is not a traditional AI app, but rather a normal social product where AI is brought in wherever a deterministic rule can't keep up. The interesting parts are the cost, reliability, and prompt-discipline choices, not the fact that an LLM is making categorization choices.

### What Claude Haiku does in the live app

| Surface | What it produces | How it's wired |
|---|---|---|
| Content classification | Categorizes a saved URL as `food / place / book / movie / music / article` | Domain allow-list (40+ known publishers) bypasses the LLM ~70% of the time; Haiku only runs on ambiguous URLs. ~10 output tokens per call. |
| Taste scoring | 5-dim integer scores (acclimation, velocity, curiosity, provenance, commitment) for every saved item | Forced `tool_choice` against a strict JSON-schema tool — the model **cannot** return free-form text. Replaced an earlier "JSON-in-prompt" approach that drifted ~5% of the time. |
| Article tag inference | 3–5 topic tags from a title alone, when no metadata is available | No URL fetch; the title carries enough signal for most articles. |
| Music genre fallback | Genre tags when Last.fm has no coverage (K-pop, Mandopop, indie international) | Triggered only on Last.fm miss — caches the result on the canonical music row so future saves are free. |
| Shared-vibes match | 3 short editorial phrases describing what two users' taste have in common ("niche izakayas", "cerebral fiction") | Built into the user-to-user match endpoint; runs once per match request, results cached. |
| Monthly taste wrap | Structured JSON for a monthly recap card — headline, intro, per-dimension callouts, closing line | Output is a versioned JSON shape the frontend renders directly into a paged story view. Wraps are persisted so re-opens never re-bill. |
| Taste summary | One-paragraph editorial summary of a user's profile, with bolded key phrases | Regenerated only when the dimension vector materially changes. |

### Things learnt the hard way: 

- **Forced tool use is the only structured-output guarantee.** Asking Haiku to "return JSON" via system prompt drifts. Calling it with `tool_choice={"type": "tool", "name": "..."}` and a strict input schema makes malformed output impossible. Migrating taste scoring to this pattern eliminated the ~5% NULL-score rate that was silently degrading recommendations.
- **Markdown fences leak even when the prompt forbids them.** Every JSON-out path strips ` ```json ... ``` ` defensively before parsing. The bug surfaced as taste scores silently falling through to `unknown` and a vision-fallback thrashing the API quota.
- **Prompt injection lives in user data.** Wrap generation embeds usernames and saved titles in the prompt — both are user-controlled. Mitigations: location strings are regex-sanitized to a 100-char allow-list; structured data is wrapped in `<data>...</data>` tags with a system instruction to treat the contents as data only.
- **Cost-control by routing.** Most traffic never hits an LLM: domain classification, canonical content dedup, and cached music/book lookups all short-circuit before the API call. The Haiku spend is on the long tail that genuinely needs reasoning.
- **AI calls don't block requests.** Every Claude call runs on an ARQ-backed Redis queue (production) or inline in dev. The save flow returns in <300ms; scoring, tag inference, summary regeneration all happen out-of-band. A failed Haiku call is a queue retry, not a 500.

---

## AI tooling

As I don't have a formal background in coding, I focus on architecting, designing, and review; more often than not, I'm asking questions on what the agent wrote and why it wrote it that way - my focus is making the code defensible, safe, and scalable for a large number of users. The rules that allow the project to progress quickly are governed in the codebase by a CLAUDE.md file, custom skills, hooks, and a lessons file.

### Architecture and data-model decisions:

- **Canonical-first data model.** Every saved item points at a `CanonicalContent` (or `Place`) row keyed by an external identifier (TMDB ID, Open Library work key, Google Place ID). Two users saving the same restaurant share one canonical row; their `SavedItem`s differ. Taste scoring runs once per canonical row, not per save — same dedup logic enables the recommendation engine.
- **Forced tool use for structured output.** Every Claude call that produces structured data uses `tool_choice={"type":"tool","name":"..."}` against a strict input schema, not "return JSON" in the system prompt. This was a migration from an earlier approach that drifted ~5% of the time and silently corrupted taste scores. The decision: never trust schemaless model output in a production data path.
- **AI off the hot path.** Every Claude call runs on an ARQ-backed Redis queue, never inline in a request handler. The save flow returns in <300ms; scoring, summary regeneration, and push fanout happen in the background. A failed Haiku call is a queue retry, not a 500.
- **Domain pre-filter for cost.** A 40-domain allow-list classifies known publishers (Substack, NYT, Letterboxd, Pitchfork, etc.) deterministically, bypassing the LLM. The LLM only runs on ambiguous URLs — keeps inference spend on the long tail that actually needs reasoning.
- **Connection pooling, rate limiting, JWT type claims.** Every endpoint walks through a 10-item security checklist (rate limit, capped list inputs, `Literal[...]` enums, SSRF guard with redirect re-check, `EmailStr`, JWT type/purpose distinction, bounded DB pools). The checklist is in `CLAUDE.md` and gets applied to every new endpoint.

### Project-level testing discipline:

- **TDD or it doesn't ship.** A failing test must exist before any production code; if code lands first, it gets deleted and rewritten test-first. After bug fixes, an E2E test gets recommended for any path that could crash the app.
- **New-field audit, 7 layers.** Adding a column to a model triggers a checklist: DB model + migration → services (save + copy paths) → API response serializers → social/feed serializers → mock-return-value tests → seed scripts → iOS write-side models on **both** the main app and the share extension, with a decoder round-trip test. The rule cites an April 2026 incident — every iOS place save was landing in production with `NULL` address because the share-extension model silently dropped an unknown JSON key. The audit is the fix that prevents the next one.
- **Verification gate.** No "should work" or "probably passes." A specific verification command is identified, run fresh, and its full output is read before any task is claimed complete.
- **Change-impact analysis.** Before modifying any shared function or model, all callers are grep'd and confirmed to still receive the right shape. A fix that solves one path and silently breaks a sibling is worse than no fix.

### Skills, .md files, and other rules to maintain code cleanliness and scalability:

- **`CLAUDE.md`** — the project's operating manual. 13 numbered iron laws (TDD, systematic debugging, verification gate, change-impact analysis, new-field audit, iOS/web parity, etc.) plus a security checklist, fetcher gotchas, and a parity table. The agent re-reads this every session.
- **`.claude/skills/audit/`** — a pre-commit review skill I wrote. Diffs uncommitted changes against `HEAD`, runs an audit checklist (band-aid detection, suppressed errors, security gaps, cross-module breakage), and reports findings before I commit. Invoked with `/audit`.
- **`.claude/skills/ios/`** — a workflow skill that wraps [XcodeBuildMCP](https://github.com/cameroncooke/XcodeBuildMCP) for iOS dev: build, test, screenshot, log-capture, simulator UI-tree inspection. Replaces a manual Xcode/simulator dance.
- **PostToolUse Bash hook.** After every shell command, a Haiku-powered subagent checks whether it was a `git push` and, if so, ticks off any items in `tasks/todo.md` that the push completed. The hook is in `.claude/settings.json` — cheap automation that keeps the plan accurate without manual upkeep.
- **`tasks/lessons.md`** — every correction I give the agent gets converted into a generalizable rule. Real entries: *Claude Haiku wraps JSON in markdown fences ~5% of the time, strip them defensively; Open Library work-level covers default to the original-language jacket, do a two-step work→edition lookup for English; Cloudflare tunnel strips URL fragments from redirects, never put a JWT after `#`.* A correction costs me once.
- **iOS/web parity table.** A live table in `CLAUDE.md` lists every user-facing feature and which clients have it. Every new web feature triggers a "does iOS need this?" check before it ships. Prevents the platform drift that's normally inevitable when one person ships two clients.
- **MCP servers wired in:** GitHub (PR/issue automation), Sentry (error triage), Vercel (deploy/env management), XcodeBuildMCP (iOS), Pixellab (asset gen). The agent reaches into these directly so I don't context-switch into another tab.

---

## Architecture at a glance

```
┌─────────────────┐    ┌──────────────────┐
│   iOS (SwiftUI) │    │  Web (React/Vite)│
│   + Share Ext   │    │   on Vercel      │
└────────┬────────┘    └─────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     │  HTTPS (JWT)
                     ▼
         ┌────────────────────────┐
         │   FastAPI on Render    │
         │  ──────────────────    │
         │   curioApp/api/*       │  ← endpoints
         │   curioApp/agent/*     │  ← Claude calls
         │   curioApp/fetchers/*  │  ← OG/TMDB/OL/Last.fm
         │   curioApp/services/*  │  ← scoring, summaries
         │   curioApp/jobs.py     │  ← ARQ dispatcher
         └─────────┬──────────────┘
                   │
       ┌───────────┼────────────┐
       ▼           ▼            ▼
   PostgreSQL    Redis        Vercel Blob
   (Neon prod)  (ARQ queue)  (image CDN)
```

- **Save path** (the hot path): iOS Share Extension or web grabs a URL → backend resolves canonical content (TMDB / Open Library / Last.fm / Apple+Google Maps / Open Graph) → dedup against canonical tables → enqueue scoring → return in <300ms.
- **Scoring path** (background): ARQ worker picks up the job → Haiku tool-use scores 5 taste dimensions, location-aware → write to `taste_scores` JSON column → trigger downstream effects (taste summary regen, push notification to followers).
- **Feed path** (the other hot path): paginated query joining places + saved items, ranked by curated time, with social signals (likes, comments, follows) and feed-add provenance baked in.

More detail in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Tech stack

| Layer | Choice |
|---|---|
| iOS | Swift / SwiftUI, Kingfisher for images, Universal Links + Smart App Banner |
| iOS Share Extension | Native `NSExtensionPrincipalClass` — works system-wide, including Safari, Maps, Spotify, Letterboxd |
| Web | React + Vite + Tailwind, deployed on Vercel with edge functions for OG meta tags |
| Backend | FastAPI + SQLAlchemy + Alembic, async throughout |
| Auth | JWT with type/purpose claims, bcrypt direct (not passlib), `slowapi` rate limits per endpoint |
| DB | Postgres (Neon) in prod, SQLite in dev — pooled connections (10/20/30s timeout/pre-ping) |
| Queue | ARQ on Redis — separate Render worker process |
| AI | Anthropic SDK (`claude-haiku-4-5`), forced tool use for structured output |
| Images | Vercel Blob CDN — proxied at save time, derived ext from magic bytes |
| Observability | Sentry (frontend + backend) with PII masking |
| CI | GitHub Actions, internal API key separate from JWT signing key |

---

## Selected operational wins

A few recent commits that show what AI-leveraged engineering looks like in practice:

- **`1dc6859 fix(taste-scoring): enforce 5-dim output via tool use; drop JSON-in-prompt`** — root-caused a long-tail of NULL taste scores to schema-free JSON drift; migrated to forced `tool_choice` with strict input schema. Eliminated the failure mode entirely.
- **`2e56d72 fix(notifications): serialize before commit to kill N+1 on GET /api/notifications`** — N+1 queries on the notifications endpoint were caused by serializer access *after* commit; pre-serializing inside the txn collapsed it to a single query.
- **`16c89f8 fix(blob-proxy): derive ext from content-type, not URL-encoded filename`** — image proxy was reading the file extension off URL-encoded paths, breaking on filenames with `%20`. Switched to magic-byte sniffing with a HEIC brand check.
- **`2b9ddbd fix(location): make provenance scoring resilient to moves + retries`** — the location-aware provenance prompt anchored on a user's home city, but a stale value during a move caused inconsistent scores on retry. Made the prompt deterministic across retries and added a fallback to cultural-specificity scoring when location is unavailable.
- **`f3ed7d7 feat(ios-feed): toast on Curious tap; ⋯ menu for non-own; comment icon`** — three independent UX issues found and fixed in one session, each with its own test (`CuriousToastMappingTests` locks all three case-to-toast mappings to prevent silent-catch regressions in CI).

---

## About this repo

This is a one-page record of the engineering, not a code drop. The product itself runs at the links at the top, give it a try! 

If any questions, feel free to email: hello@trycurioapp.com.
