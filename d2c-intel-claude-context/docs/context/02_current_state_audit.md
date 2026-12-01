# 02 — Foundation audit: the Scoutwise codebase

Source: direct read of `main` @ `2f452f3` on 1 Dec 2026, plus `CONTEXT.md` (dated 12 Oct 2026). About 2,800 lines in 30 files.

This describes what we are building **on**. The product we are building is in `01` and `05`.

## Reuse map

| Scoutwise piece | Reuse for the new product | Change needed |
|---|---|---|
| Supabase auth, HTTP-only cookies, session refresh (`main.py`) | Accounts for watchlists and reports | Verify email-callback flow end to end (ISSUE-04) |
| `_require_user`, `_supabase_rest`, RLS pattern | All new tables and routes | Better error mapping (ISSUE-08) |
| Apify connect + AES-GCM token storage (`credentials.py`) | Ad Library and marketplace runs | None |
| Idempotent launch + spend cap (`start_scan`) | Snapshot launches | Generalise from "scan" to "snapshot of a source" |
| `estimate_scan` + measured actor costs (`pricing.py`, `actors.yaml`) | Cost estimate per watchlist run | Unknown-cost handling (ISSUE-02), one source of truth (ISSUE-06) |
| Marketplace actors + field maps | Layer 1 for non-Shopify brands; later marketplace-presence layer | Verify field maps on live data (ISSUE-07) |
| Dataset import (`_refresh_scan_runs`) | Importing ad and marketplace datasets | Pagination/resume (ISSUE-05) |
| AI provider router + fallback (`ai_providers.py`) | Ad classification, insights, concepts | Structured-output prompts per task; evals |
| Plan autosave pattern (`app.js`) | Watchlist editing | Reuse pattern |
| Category templates (`discovery.py`, has a pet-care profile) | Suggesting marketplace phrases per brand | Minor |
| Legacy CLI pilot code (`backend/scrapers/*`, `brands.yaml`, `queries.yaml`) | Not used | Move to `legacy/` |

## Repository map

```
index.py                         # Vercel entry: from backend.api.main import app
vercel.json                      # all routes -> index.py, maxDuration 30s
requirements.txt                 # fastapi, httpx, cryptography, PyYAML, python-dotenv, uvicorn (pinned)
.env.example                     # variable names only
public/index.html|app.js|styles.css   # single-page app, vanilla JS (~460 lines)
backend/api/main.py              # FastAPI app, all routes (~690 lines)
backend/api/pricing.py           # estimate_scan()
backend/api/research.py          # build_actor_jobs(), observation_row()
backend/api/discovery.py         # rule-based category templates (incl. a pet-care profile)
backend/api/ai_providers.py      # OpenRouter -> Gemini -> template fallback
backend/api/credentials.py       # AES-GCM encrypt/decrypt for Apify tokens
backend/processors/field_maps.py # per-platform input builders + field maps
backend/config/actors.yaml       # chosen actors, measured costs, input templates, guardrails
backend/config/locations.yaml    # 36 starter localities across 8 cities
backend/config/brands.yaml       # tissue-pilot brand universe (not used by web app)
backend/config/queries.yaml      # tissue-pilot queries (not used by web app)
backend/scrapers/common.py, apify_rest.py  # legacy CLI pilot helpers (not used by web app)
supabase/migrations/202610020001_scoutwise_foundation.sql
supabase/migrations/20261012063102_research_execution.sql
tests/test_*.py                  # 11 tests across 5 modules
```

## Architecture

```
Browser (public/app.js)
   │  fetch /api/* with HTTP-only cookies (scoutwise_access, scoutwise_refresh)
   ▼
FastAPI (backend/api/main.py) on Vercel Python function (30s max)
   ├── Supabase Auth REST  (/auth/v1/signup, token, user, logout)
   ├── Supabase PostgREST  (/rest/v1/*) with the *user's* JWT → RLS enforces ownership
   ├── Apify REST          (users/me, acts/{id}/runs, actor-runs/{id}, datasets/{id}/items)
   │                        using the user's decrypted token
   └── OpenRouter / Gemini (suggestions only), keys server-side
```

There is no background worker. Apify runs continue remotely; status refresh and dataset import happen **when the user opens a scan** (`GET /api/scans/{id}`).

## Routes (all in `backend/api/main.py`)

| Route | Auth | Purpose |
|---|---|---|
| `GET /`, `GET /auth/callback` | – | Serve SPA |
| `GET /api/health` | – | Liveness |
| `GET /api/meta` | – | Platforms + locality config (`locations` is a dict keyed by city) |
| `GET /api/integrations` | – | Which providers are configured (no secrets) |
| `GET /api/session` | cookie | Session state; refreshes expired access token via refresh cookie |
| `POST /api/suggestions` | – | Scope suggestions |
| `POST /api/estimate` | – | Cost estimate |
| `POST /api/apify/validate` | optional | Validate token; encrypt + upsert if signed in |
| `POST /api/auth/signup` | – | Signup with `redirect_to = SCOUTWISE_SITE_URL/auth/callback` |
| `POST /api/auth/session` | – | Exchange callback tokens (via refresh grant) for HTTP-only cookies |
| `POST /api/auth/login`, `/logout` | – / cookie | Password login, logout |
| `POST /api/plans`, `GET /api/plans` | user | Create / list plans |
| `GET/PUT /api/plans/{id}` | user | Read with last 20 scans / autosave |
| `GET /api/apify/status` | user | Is an Apify connection saved |
| `POST /api/plans/{id}/scans` | user | Idempotent scan start: estimate check → jobs → DB rows → start actors |
| `GET /api/scans/{id}` | user | Refresh active runs, import datasets, return paginated observations |

## Data model (Supabase, all tables RLS-scoped to `auth.uid() = user_id`)

| Table | Key columns | Notes |
|---|---|---|
| `research_projects` | id, user_id, name, brief jsonb, scope jsonb, lifecycle_status | Draft/ready/running/completed/partial/failed |
| `apify_connections` | user_id (unique), encrypted_token, account_label | AES-GCM `v1.` format |
| `research_scans` | id, project_id, idempotency_key (unique per user), status, scope, estimate, completed_at | One per launch |
| `research_runs` | id, scan_id, project_id, platform, actor_run_id, default_dataset_id, run_scope, status, item_count, actual_cost_usd, error_message | One per actor job; `platform` check-constrained to the 5 marketplaces |
| `market_observations` | id, run_id, platform, item_index (unique with run_id), payload jsonb {normalized, raw, run_scope}, source_url | Raw actor item always preserved |

## Scan pipeline

1. `start_scan` re-estimates from the saved plan; refuses if over cap (409).
2. `build_actor_jobs` creates one job per (platform × locality × query group). Zepto takes all localities in one job; Blinkit takes at most 5 queries per job; Amazon/Flipkart one national job.
3. Max 36 jobs per scan; started concurrently (semaphore 8). Idempotency key prevents duplicate paid runs on replay.
4. `get_scan` polls active runs; on success imports up to 4 datasets per request, first 1,000 items each, in batches of 100, upserting on (run_id, item_index).
5. Observations are returned 200 per page with exact total.

## Configured actors (`backend/config/actors.yaml`, measured in a ~$0.39 pilot on 29 Sep 2026)

| Platform | Actor | Scope input | Observed cost basis | Notable fields |
|---|---|---|---|---|
| Blinkit | `fascinating_lentil/blinkit-quick-commerce-scraper` | locationName + lat/long | $0.009 / 20 items | rank, MRP, price, pack size |
| Zepto | `memo23/zepto-product-scraper` | ["Locality, City"] list | $0.0365 / 40 | storeId, resolved location |
| Instamart | `solidcode/swiggy-scraper` | city enum + area | $0.01 / 40 | isAd (sponsored) |
| Amazon.in | `clearrun/amazon-products` | national | $0.33 / 40 | rank, sponsored, badges |
| Flipkart | `scrapers_lat/flipkart-products-scraper` | national | **$0.0 / 10 (free in test)** | AI attributes, pack size in subtitle |

## Verification status

| Item | Status |
|---|---|
| App imports and serves `/api/health`, `/api/meta` | **VERIFIED** (TestClient, Python 3.13) |
| `estimate_scan` returns sane numbers | **VERIFIED** (sample: Zepto + Amazon + Flipkart, 2 phrases, 1 locality → $0.37 est / $0.55 buffered; Flipkart shows $0) |
| Unit tests | **VERIFIED: 10 of 11 pass only with `PYTHONPATH=backend`; `test_api` fails to import.** The README command fails out of the box. See ISSUE-01 |
| Supabase migrations applied, RLS metadata present | REPORTED |
| Supabase reachable with publishable key | REPORTED (8 Oct) |
| Email confirmation → callback → session cookies | **UNVERIFIED** end to end (redirect URL fix made; no successful callback confirmed) |
| Apify token validation | REPORTED working (HTTP 200s in logs); later issue reported, not diagnosed |
| A real paid scan end to end, field maps against live output | **UNVERIFIED** |
| Live AI provider suggestions | **UNVERIFIED** (earlier attempts fell back to templates) |
| Vercel deployment | **UNVERIFIED** / not done |
| RLS isolation between two users | **UNVERIFIED** |

## Frontend notes (`public/app.js`)

- Single `state` object; `api()` wrapper over fetch; wizard steps painted by `paintStep()`.
- Autosave: `scheduleDraftSave()` → `persistDraft()` (PUT) with `flushDraft()` before navigation/scan.
- Localities chosen from `/api/meta`, max 10.
- Scan view paginates 200 rows; `refreshScan()` re-calls `GET /api/scans/{id}`.
- Email-callback handling in `finishEmailConfirmation()` reads the URL fragment and posts tokens to `/api/auth/session`.
