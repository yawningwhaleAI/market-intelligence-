# 05 — Main product spec: D2C competitive-intelligence engine

Status: this is the product being built. Stage numbers refer to `04_roadmap.md`.

## 1. Why

The owner wants one reusable engine he can point at any D2C / consumer brand (for example a startup that comes to campus) to produce a credible competitive teardown, ad concepts and an ongoing weekly digest. Scoutwise provides the foundation: accounts, autosave, budgeted and idempotent Apify runs, marketplace actors, AI routing. This product makes the experience **brand-centric** (watchlists of brands) rather than Scoutwise's **search-phrase-centric** scans, which remain available as a feature.

## 2. Core concepts

| Concept | Meaning |
|---|---|
| **Watchlist** | A named set: one focal brand + 3–8 competitors, owned by a user. Lives alongside research plans. |
| **Brand** | Name, website URL, optional Shopify store URL, Meta Ad Library page URL/ID, marketplace search phrases, aliases. |
| **Source** | Where data comes from: `shopify_catalog`, `meta_ad_library`, existing marketplace platforms. |
| **Snapshot** | One timestamped collection of a source for a brand. Immutable once stored. |
| **Change** | A computed diff between two snapshots: new product, removed product, price change, discount change, stock change, new ad, ad stopped. |
| **Insight** | An AI- or rule-generated statement that **must cite** the snapshot rows or ads it is based on. |
| **Report** | A rendered teardown: data sections + insights + a human-written "My recommendations" section. |

## 3. Data sources

### 3.1 Shopify catalogue (cheap, no Apify needed)

- Many Indian D2C brands run on Shopify. A public storefront usually exposes `/<store>/products.json?limit=250&page=N`.
- **VERIFIED (1 Dec 2026):** `https://thezoomiesstore.in/products.json?limit=5` returns `{"products": [...]}` with `title`, `vendor`, `product_type`, `created_at`, `updated_at`, and variants with `price`, `compare_at_price`, `available`, `title`.
- Use it for: assortment, new launches (`created_at`), price and MRP (`compare_at_price`), discount depth, availability per variant, pack-size text from variant titles.
- Detection: a store is Shopify if `/products.json` returns this shape; otherwise mark the brand "catalogue: manual/other" and fall back to marketplace scans.
- Politeness: one request per page, ≥2 s between requests per domain, identify with a clear User-Agent, honour HTTP 429/robots disallow, cap pages per run. Public data only, no logins.
- Can run server-side with `httpx` (no Apify cost). If Vercel timeouts bite, run it as a small Apify actor or scheduled job later.

### 3.2 Meta Ad Library (via Apify)

Candidate actors found in the Apify Store on 1 Dec 2026 (prices as listed for the FREE tier; re-check before use):

| Actor | Listed pricing | Inputs (summary) |
|---|---|---|
| `apify/facebook-ads-scraper` (official) | ~$0.0058 per ad (+ optional e-commerce enrichment) | `startUrls`, `resultsLimit`, `activeStatus`, `onlyAdsNewerThan` |
| `curious_coder/facebook-ads-library-scraper` | ~$0.00075 per ad | `urls`, `limitPerSource`, `scrapePageAds.countryCode/activeStatus` |
| `automation-lab/facebook-ads-library` | $0.005 per run + ~$0.0005 per ad | `searchQueries`, `pageUrls`, `country`, `activeStatus`, `maxAds` |
| `memo23/facebook-ads-library-scraper-ppe` | $0.005 start + ~$0.0005 per result | `startUrls`, `searchTerms`, `advertisers`, `searchCountries` |

**Choose by pilot**, exactly as the marketplace actors were chosen: run each shortlisted actor once on 2 brands, country `IN`, active ads only, ≤20 ads. Score on: page targeting works, ad start date present, creative text/image/video URL present, platforms (FB/IG), stability, cost. Record results in `actors.yaml` under a new `ad_sources:` block with date and sample size.

What to extract per ad: ad ID, page name/ID, start date, active status, platforms, primary text, headline, CTA, landing URL, media type and URL, number of variants if exposed.

Honesty rule: for most Indian ads the Ad Library shows **which ads run and since when, not spend, impressions or results**. "Running for 45 days" is a proxy, not proof of performance. Say so in every report.

### 3.3 Marketplace presence (reuse existing scans)

For each brand, generate marketplace search phrases (brand name + core product terms) and reuse the existing `build_actor_jobs` path. Gives price/pack/rating/sponsored-slot presence on Amazon, Flipkart and quick-commerce.

### 3.4 Later layers (Stage 7)

- **Customer voice:** marketplace and site reviews per brand → complaint/praise themes, unmet needs, per-brand sentiment; never store or show reviewer names.
- **Marketplace presence:** reuse category scans with brand phrases → price, rating, sponsored-slot share on Amazon/Flipkart/quick-commerce.
- **Content cadence:** Instagram/YouTube posting frequency and formats.
Each needs a small approved pilot, recorded costs and its own honesty notes.

## 4. Schema additions (draft migration, apply only with approval)

```sql
-- 2026xxxx_d2c_watchlists.sql (DRAFT)
create table public.watchlists (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null check (char_length(name) between 2 and 120),
  focal_brand_id uuid,
  settings jsonb not null default '{}'::jsonb,   -- cadence, sources enabled, budget
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (id, user_id)
);

create table public.tracked_brands (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  watchlist_id uuid not null,
  name text not null,
  website_url text,
  shopify_url text,
  ad_library_ref text,          -- page URL or page ID
  search_phrases jsonb not null default '[]'::jsonb,
  aliases jsonb not null default '[]'::jsonb,
  is_focal boolean not null default false,
  created_at timestamptz not null default now(),
  unique (id, user_id),
  foreign key (watchlist_id, user_id) references public.watchlists(id, user_id) on delete cascade
);

create table public.brand_snapshots (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  brand_id uuid not null,
  source text not null check (source in ('shopify_catalog','meta_ad_library','marketplace')),
  status text not null default 'queued' check (status in ('queued','running','succeeded','partial','failed')),
  actor_run_id text,
  item_count integer not null default 0,
  estimated_cost_usd numeric(12,6),
  actual_cost_usd numeric(12,6),
  error_message text,
  captured_at timestamptz not null default now(),
  unique (id, user_id),
  foreign key (brand_id, user_id) references public.tracked_brands(id, user_id) on delete cascade
);

create table public.snapshot_items (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  snapshot_id uuid not null,
  item_key text not null,       -- shopify variant id / ad id / marketplace url
  payload jsonb not null,       -- {normalized, raw}
  unique (snapshot_id, item_key),
  foreign key (snapshot_id, user_id) references public.brand_snapshots(id, user_id) on delete cascade
);

create table public.brand_changes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  brand_id uuid not null,
  from_snapshot_id uuid, to_snapshot_id uuid not null,
  change_type text not null,    -- new_product, removed_product, price_change, discount_change, stock_change, new_ad, ad_stopped
  item_key text not null,
  detail jsonb not null,        -- before/after values
  detected_at timestamptz not null default now()
);

create table public.reports (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  watchlist_id uuid not null,
  kind text not null check (kind in ('teardown','weekly_digest')),
  content jsonb not null,       -- sections, insights with citations
  human_recommendations text,   -- written by the user
  created_at timestamptz not null default now()
);
-- Enable RLS on every table with auth.uid() = user_id policies, mirroring existing migrations.
-- Add indexes on (user_id, watchlist_id), (brand_id, captured_at desc), (snapshot_id).
```

Keep the existing Scoutwise tables untouched. Marketplace data for brands can either reuse `research_scans`/`market_observations` (link via a `watchlist_id` column) or go through `brand_snapshots`; decide in implementation and record the decision in `08`.

## 5. API (PROPOSED)

| Route | Purpose |
|---|---|
| `POST/GET /api/watchlists`, `GET/PUT/DELETE /api/watchlists/{id}` | Manage watchlists |
| `POST /api/watchlists/{id}/brands`, `PUT/DELETE /api/brands/{id}` | Manage brands |
| `POST /api/brands/{id}/detect` | Check Shopify feed / suggest Ad Library page; returns what was found, never guesses |
| `POST /api/watchlists/{id}/estimate` | Cost estimate across brands × sources |
| `POST /api/watchlists/{id}/snapshots` | Idempotent snapshot launch (same pattern as scans) |
| `GET /api/watchlists/{id}/changes?since=` | Diffs |
| `POST /api/watchlists/{id}/reports` | Generate teardown or digest |
| `GET /api/reports/{id}`, `PUT /api/reports/{id}/recommendations` | View report; save human recommendations |

Reuse `_require_user`, `_supabase_rest`, the idempotency pattern and the spend-cap check exactly as scans do.

## 6. Analysis layer

### 6.1 Deterministic first (code, not LLM)

- Price position: focal vs competitors on comparable items — median unit price, MRP vs selling price, discount depth distribution.
- Assortment: counts by product type / format; trial packs, bundles, subscriptions; gaps (formats competitors have and focal brand doesn't).
- Launch velocity: new products per brand in last 30/90 days (`created_at`).
- Promotions: free-shipping threshold (when visible), share of catalogue discounted.
- Ads: active ad count per brand, longest-running active ads, media mix (image/video/carousel), CTA mix, landing-page types (product vs collection vs home).

### 6.2 LLM second (classification and synthesis, grounded)

- Classify each ad: hook type (problem, social proof, offer, ingredient/quality proof, emotional, founder story), offer type, format. Use structured JSON output with an enum schema; temperature low.
- Write insights **only from the computed tables and classified ads passed in the prompt**; each insight must include `evidence` (ids of rows/ads) and `confidence`. Reject and retry any insight without evidence.
- Ad concept generator: 10 concepts for the focal brand. Each concept has: target audience, hook, offer, format (static/carousel/video/UGC), primary text, headline, CTA, the competitor pattern it responds to (with evidence ids), and why it suits the focal brand (citing its catalogue/price facts). Label clearly as ideas, not predictions.
- Visual mockups (Stage 7): optional image generation for top concepts, clearly labelled as AI mockups, never using competitor logos, real people or copyrighted characters.
- Use the existing provider router (OpenRouter → Gemini → fallback). If no provider is available, the report still renders with deterministic sections only.

### 6.3 Evals (required before showing AI insights to anyone)

- Hook-classification eval: 40 hand-labelled ads from 2–3 brands; report accuracy and a confusion matrix; target ≥80% before enabling.
- Insight grounding check: automated test that every insight cites ≥1 existing evidence id and that numbers quoted in the text match the computed tables.
- Track cost per report (tokens + Apify) and show it.

## 7. Report (teardown) structure

1. Scope and caveats (sources, dates, what the data cannot show).
2. Snapshot: catalogue size, price bands, discount depth per brand.
3. Assortment map and gaps.
4. Launches in last 90 days.
5. Ads: active counts, longest-running ads with thumbnails/links, hook and format mix.
6. 10 ad concepts for the focal brand.
7. **My recommendations** — written by the user (the app provides an empty, required section).
8. Appendix: method, costs, raw data export link.

Render as a shareable read-only page (owner decides whether links are public); export CSV for raw data.

## 8. Weekly digest (Stage 6)

- Scheduled snapshot per watchlist (cadence in `watchlists.settings`), diff vs previous, short email: top changes per competitor, new ads, price moves, launches.
- Scheduling options to evaluate: Vercel Cron, Supabase scheduled functions, or Apify schedules + webhook. Each needs a way to act on the user's behalf without a service-role key in the web app; this is an **architecture decision for the owner** (see `08`).
- Spend cap per watchlist per month; skip and notify when exceeded.

## 9. Cost model (illustrative, re-measure in pilot)

For 1 focal + 5 competitors, weekly:
- Shopify catalogues: no Apify cost.
- Ads: ~6 brands × ≤50 active ads × $0.0005–$0.006 per ad ≈ **$0.15–$1.75 per snapshot** depending on actor.
- Marketplace presence: reuse existing estimates (Amazon is the expensive one at ~$0.008/result in the pilot).
- LLM classification of ~300 ads: small; measure tokens per ad in the pilot.

## 10. Worked example: Zoomies (for the first test)

- Focal: Zoomies (thezoomiesstore.in, Shopify, premium dog and cat food and treats; trial packs, "super saver" bundles, lab reports as a trust signal; recent launches include freeze-dried treats and fresh tuna; free shipping above ₹599 shown on site, 1 Dec 2026).
- Competitors: to be chosen by the owner (other premium pet-food D2C brands); the app must not invent them.
- Questions the first teardown should answer: price per kg vs competitors; whether competitors also use lab-report / transparency hooks; who is launching freeze-dried or fresh lines and at what price; how Zoomies' bundle discounts and shipping threshold compare.

## 11. Acceptance per stage

**Stage 1 — Watchlist + catalogue**
- [ ] Create a watchlist with 1 focal + 3 competitors; Shopify detection reports found / not found honestly.
- [ ] Snapshot stores every variant with price, MRP, availability; re-running a day later produces correct `brand_changes`.
- [ ] Diff tests with fixture JSON (new, removed, price up/down, back in stock).

**Stage 3 — Ads**
- [ ] Actor chosen by recorded pilot; costs in `actors.yaml`.
- [ ] Active ads per brand stored with start date and creative fields; estimate vs actual shown.

**Stage 4–5 — AI layer + report**
- [ ] Deterministic sections render without any AI provider.
- [ ] AI sections pass the grounding test; hook classifier meets the eval target.
- [ ] "My recommendations" section present and saved.
- [ ] Caveats section always present.

**Stage 6 — Digest**
- [ ] Owner-approved scheduling design implemented; digest sent for one watchlist; spend cap enforced.
