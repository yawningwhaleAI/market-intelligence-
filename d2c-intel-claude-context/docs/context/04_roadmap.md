# 04 — Roadmap

Build the competitive-intelligence engine on the Scoutwise foundation, in stages. Each stage ends with tests passing, docs updated, a summary of what changed and how it was verified (VERIFIED / UNVERIFIED), and **no push, deploy, live migration or paid run without approval**.

Target: a Zoomies teardown produced from the product by the end of Stage 5.

---

## Stage 0 — Foundation fixes the product depends on (1–2 days)

Only what the new product needs; see the table at the top of `03_known_issues.md`.

- Tests run from repo root (ISSUE-01); check no secrets tracked; move legacy pilot code to `legacy/`.
- Auth return journey verified: signup → email confirm → sign in → sign out → sign in (ISSUE-04).
- Cost estimate: unknown/zero cost priced conservatively and labelled (ISSUE-02); one source of truth for expected results (ISSUE-06).
- Dataset import paginated and resumable (ISSUE-05).
- Supabase error mapping (ISSUE-08).
- Generalise the run machinery: extract the idempotent launch + estimate + spend-cap + poll/import logic from `start_scan`/`_refresh_scan_runs` into reusable helpers that both category scans and brand snapshots can call. Existing scan behaviour must not change (tests prove it).

Acceptance
- [ ] Full test suite passes from repo root.
- [ ] Manual auth script A in `07` passes locally.
- [ ] Existing category-scan tests still pass after the refactor.
- [ ] No secrets in tracked files (state how checked).

---

## Stage 1 — Watchlists + Shopify catalogue tracker (2–3 days, free)

- Migration for `watchlists`, `tracked_brands`, `brand_snapshots`, `snapshot_items`, `brand_changes` (draft in `05` §4). Apply locally / to a dev project only; live project needs approval.
- Watchlist CRUD (API + UI), autosaving like plans.
- Brand source detection: Shopify feed found / not found, reported honestly.
- Shopify catalogue snapshot: paginate `products.json`, polite rate, store every variant; normalise price, MRP, discount, availability, pack-size text, `created_at`.
- Change detection between snapshots.

Acceptance
- [ ] Zoomies + 3 owner-chosen competitors: snapshot stores all variants; counts match the live feeds.
- [ ] Second snapshot produces correct changes (fixture tests: new, removed, price up/down, discount change, back in stock).
- [ ] Non-Shopify brand shows "catalogue not detected" and offers marketplace scan instead.

---

## Stage 2 — Comparison views (2 days)

- Pack-size parser → base unit; unit price (₹/100 g, ₹/kg, ₹/unit) with a confidence flag.
- Per-brand: catalogue size, price bands, median unit price, share discounted, discount depth, trial packs/bundles/subscriptions, launches in last 30/90 days.
- Assortment matrix (brand × product type/format) highlighting gaps for the focal brand.
- CSV export.

Acceptance
- [ ] Parser table tests for common Indian pack formats ("500 g", "1 kg", "Pack of 3 x 70 g", "2 x 1 L", "12 pouches").
- [ ] Every number in the views reconciles with stored rows (test).

---

## Stage 3 — Ad intelligence (2–3 days + ~$0.20 approved pilot)

- With approval, pilot 3–4 Ad Library actors (list in `05` §3.2) on 2 brands, country IN, active ads, ≤20 ads each. Record a scorecard and costs in `actors.yaml` under `ad_sources:`.
- Ad snapshot per brand through the generalised run machinery (estimate, cap, idempotency).
- Store per ad: id, page, start date, active status, platforms, text, headline, CTA, landing URL, media type/URL.
- Views: active ad count, longest-running ads, format mix, landing-page types; new/stopped ads as changes.

Acceptance
- [ ] Actor chosen from a recorded pilot.
- [ ] Ad counts in DB equal dataset counts; estimate vs actual shown.
- [ ] Every ads view shows the Ad Library caveat.

---

## Stage 4 — AI layer (2–3 days)

- Ad classification (hook, offer, format) with structured JSON output; eval set of 40 hand-labelled ads; target ≥80% before enabling.
- Grounded insights: generated only from computed tables and classified ads; each cites evidence ids and a confidence; automated grounding test.
- Ad concept generator: 10 concepts for the focal brand, each linked to the competitor pattern it responds to; labelled as ideas.
- Token cost tracked per run. Works in degraded mode (deterministic sections only) if no provider is available.

Acceptance
- [ ] Classifier eval report committed (accuracy, confusion matrix, date, model).
- [ ] Grounding test passes on fixtures; numbers in text match tables.

---

## Stage 5 — Teardown report (2 days)

- Report page with sections in `05` §7; required "My recommendations" editor; caveats always present; costs shown.
- Share link (private by default; public only if the owner decides, see `08`).

Acceptance
- [ ] Zoomies teardown generated end to end; owner reviews it.

---

## Stage 6 — Weekly digest (after owner approves the scheduling design)

- Scheduled snapshots per watchlist, diff, short email digest; monthly spend cap per watchlist.

---

## Stage 7 — Later layers

Customer-review mining, marketplace presence (reuse category scans per brand), sponsored-slot share, Instagram/YouTube cadence, AI ad mockups. Each starts with a small approved pilot and its own honesty notes.

---

## Deployment (any time after Stage 5, with approval)

Vercel env vars entered by the owner; `SCOUTWISE_SITE_URL` and Supabase redirect URLs set to production; secure cookies; smoke test from `07`. Watch Vercel's 30s limit — long snapshots may need a background job.
