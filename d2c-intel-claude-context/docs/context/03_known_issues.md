# 03 — Foundation issues (Scoutwise codebase)

Found by reading `main` @ `2f452f3` on 1 Dec 2026. Severity: **P0** blocks the core journey or misleads users about money; **P1** important; **P2** cleanup. Line numbers are approximate; re-check before editing.

## Which ones matter for the new product

Fix these as part of roadmap Stage 0, because the competitive-intelligence engine depends on them:

| Issue | Why the new product needs it |
|---|---|
| ISSUE-01 tests | Can't build safely without a working suite |
| ISSUE-04 email confirm / return journey | Watchlists and reports are account-bound |
| ISSUE-02, ISSUE-06 cost estimates | Every paid snapshot uses the estimate |
| ISSUE-05 dataset import | Ad and marketplace datasets must import completely |
| ISSUE-08 error mapping | New tables will hit RLS/constraint errors during development |
| ISSUE-10 schema constraint | New sources need new tables or a wider constraint |

Fix when touched or later: ISSUE-03 (only if Blinkit is used), ISSUE-07 (when marketplace layer is used), ISSUE-09, and the P2 list.

## P0

### ISSUE-01 — Test suite does not run as documented
- `README.md` says run `python -m unittest discover -s tests -p "test_*.py"` from the repo root. Every test module fails with `ModuleNotFoundError: No module named 'api'`.
- Tests import `api.main`, `api.pricing` etc., but the code is the `backend.api` package and uses relative imports (`from ..processors.field_maps ...` in `backend/api/research.py`).
- With `PYTHONPATH=backend`, 10 of 11 tests pass; `test_api` still fails with "attempted relative import beyond top-level package".
- **Fix:** change test imports to `from backend.api.main import app` (etc.) and run from the repo root, matching how `index.py` imports the app. Add `__init__.py` files if needed for clarity. Update README. Add a one-line `make test` or script.

### ISSUE-02 — Flipkart cost is estimated as $0
- `actors.yaml` records `cost_usd_per_10: 0.0  # free in test`, so `pricing._actor_rate` returns 0 and every estimate shows Flipkart as free.
- Users will see a misleading estimate; actual charges (platform usage, proxies) may be non-zero.
- **Fix:** treat a zero or missing measured cost as "unknown", apply a conservative floor (e.g. the cheapest measured QC rate, or a configurable `fallback_cost_usd_per_item`), and show "cost not yet measured" in the UI. Re-measure when the actor is next used.

### ISSUE-03 — Estimate accepts Blinkit for localities that the scan will reject
- Only the 8 Delhi NCR localities in `locations.yaml` have `lat`/`lng`. `build_actor_jobs` raises for Blinkit without coordinates, but `estimate_scan` does not check this (the pricing test even estimates Blinkit for Mumbai localities).
- Result: the review step shows a valid estimate, then launch fails with a 422.
- **Fix:** validate coordinates in the estimate (or in `/api/meta`, mark Blinkit as unavailable for localities without coordinates) and disable the combination in the UI with an explanation. Longer term, add coordinates for other cities from a reliable source and record the source.

### ISSUE-04 — Email confirmation → session flow never verified end to end
- Code path exists (`redirect_to`, `/auth/callback`, `finishEmailConfirmation()`, `POST /api/auth/session`), but `CONTEXT.md` records no successful callback.
- Requires Supabase Auth → URL Configuration → Redirect URLs to include the exact local and production callback URLs.
- **Fix:** run the manual script in `07_testing_and_verification.md` (Auth flow) and fix whatever breaks. This is Stage 0's first job.

## P1

### ISSUE-05 — Dataset import is capped and can silently truncate
- `_refresh_scan_runs` imports at most **4 datasets per request** and only the **first 1,000 items** per dataset (`limit=1000, offset=0`). Remaining datasets wait for the next page open; items beyond 1,000 are never imported.
- On Vercel (30s `maxDuration`), many runs plus slow Supabase batch writes risk timeouts mid-import.
- **Fix:** paginate dataset items; record imported offset per run so imports resume; mark a run `succeeded` only after all items are stored; surface "importing x of y" in the UI. Consider a small background poller later (see roadmap).

### ISSUE-06 — Depth semantics differ between estimate and actor input
- Estimate assumes `depth × queries × localities` results for every platform.
- Actual inputs: Flipkart `maxProducts` and Zepto `maxItems` are **totals per run** (capped at 100 and 120 in templates), while others are per query. Estimates therefore overstate some platforms and understate nothing, which is safe but inaccurate.
- **Fix:** compute expected results per platform from the same function that builds actor inputs (single source of truth), and add a test that compares them.

### ISSUE-07 — Field mappings are unverified against live actor output
- `field_maps.py` maps fields from the 29 Sep pilot. No full paid run has been verified in the app. Amazon `brand` is often null; Amazon/Flipkart pack size sits in title/subtitle text.
- **Fix:** when the marketplace layer is used, a low-cost live run per platform (with approval); snapshot one raw item per actor into `tests/fixtures/`; add mapping tests; log unmapped/new fields.

### ISSUE-08 — Supabase errors are flattened to a generic 502
- `_supabase_rest` turns every 4xx/5xx into "Supabase could not save or load this research data…". Real causes (RLS denial, constraint violation, expired JWT) are invisible.
- **Fix:** log status code and PostgREST error code/message server-side (never tokens or payload secrets); map 401 → session expired, 409 → conflict, 42501 → permission (RLS).

### ISSUE-09 — Signup error messages hide the cause
- Any Supabase signup error returns "could not create this account". Existing user, weak password and rate limiting look identical.
- **Fix:** map known Supabase error codes to clear messages; offer "resend confirmation email" (Supabase `/auth/v1/resend`).

### ISSUE-10 — Schema blocks new data sources
- `research_runs.platform` has a check constraint limited to the five marketplaces. The D2C module (Shopify catalogues, Meta Ad Library) needs new source types.
- **Fix:** new migration that widens the constraint (or moves source types to a lookup), done in the D2C phase, not earlier.

## P2

- **ISSUE-11 — Stale docs.** `CONTEXT.md` says files are untracked on `feat/scoutwise-foundation`; code is now committed on `main`. README says Python 3.12 (3.13 also imports fine). Update both.
- **ISSUE-12 — Legacy pilot code alongside app code.** `backend/scrapers/common.py`, `apify_rest.py`, `brands.yaml`, `queries.yaml` come from the tissue CLI pilot (they reference `APIFY_TOKEN`, `SOS_SPEND_CAP_USD`, `raw_data/`, `logs/`). The web app doesn't use them. Move to `legacy/` or document clearly so nobody wires a server-wide Apify token into the web app.
- **ISSUE-13 — Naming drift.** `field_maps.py` docstrings refer to `raw_observations` columns; the app stores into `market_observations.payload.normalized`.
- **ISSUE-14 — No unit-price or brand normalization.** Results show raw pack size and price; comparison across pack sizes (₹ per kg / per 100 sheets) and brand canonicalisation are not implemented.
- **ISSUE-15 — Reads have side effects.** `GET /api/scans/{id}` patches scan and project status on every view. Acceptable now; revisit with a background poller.
- **ISSUE-16 — Model names unverified.** `.env.example` defaults (`openrouter/free`, `gemini-3.8-flash`) should be checked against providers' current model lists before relying on AI suggestions.
- **ISSUE-17 — No export.** No CSV/XLSX export of observations.
- **ISSUE-18 — Deprecation warning.** Starlette warns about the `httpx` TestClient path; harmless for now.
