# 09 — Kickoff prompt for Claude Code

Paste this into Claude Code, opened at the root of the Scoutwise repository after copying this pack in.

---

```
We're building a reusable competitive-intelligence engine for Indian D2C / consumer brands, on top
of my existing Scoutwise codebase (branch: main). Create a feature branch for this session.

The product: point it at one brand plus a few competitors and it tracks their catalogues, prices,
discounts and launches (starting with free public Shopify catalogues), then their Meta ads (hooks,
offers, formats, how long each runs), generates grounded insights and ad concepts for the focal
brand, and produces a shareable teardown report and later a weekly change digest. I'll use it to
create proof-of-work for D2C startups I apply to; the first test case is Zoomies
(https://thezoomiesstore.in).

Scoutwise is the foundation, not the goal. It already has Supabase auth with RLS, autosaving plans,
user-owned encrypted Apify tokens, budgeted and idempotent Apify runs, marketplace actors for
Blinkit/Zepto/Instamart/Amazon/Flipkart, cost estimation, and an AI provider router with a
fallback. Reuse and improve those pieces; don't rebuild them. Keep the existing category-scan
flow working as a feature.

Start by reading CLAUDE.md and every file in docs/context/ (01 and 05 describe the product;
02 and 03 describe the foundation), then README.md and CONTEXT.md, then inspect the actual code.
Treat 03_known_issues.md as leads to confirm in the code, not facts.

Build order (docs/context/04_roadmap.md):
Stage 0 — only the foundation fixes the product depends on (tests run, auth return journey works,
honest cost estimates, complete dataset import, reusable run machinery).
Stage 1 — watchlists + free Shopify catalogue tracker + change detection.
Then comparison views, ad intelligence, AI layer, teardown report, weekly digest.

Rules:
- Keep the stack (vanilla JS, FastAPI, Supabase REST + RLS, Apify, YAML config). Ask before adding
  dependencies or frameworks.
- Be explicit about limits: Ad Library shows which ads run and since when, not spend or results for
  most Indian ads; Amazon and Flipkart are national scope; localities don't verify serviceability;
  estimates may differ from actual Apify charges. Never invent competitors, prices or metrics.
- Keep credentials server-side. Never ask me to paste secrets into chat, never print .env, never
  commit .env or API keys.
- Label everything VERIFIED or UNVERIFIED; don't claim something works until you've run it.
- Run tests when appropriate. Don't push, deploy, apply migrations to the live Supabase project,
  or start any paid Apify run without my explicit approval.

Before changing code: summarise the current state of the foundation (what you verified, what you
couldn't), confirm which known issues are real, list the open questions from 08 that block
Stage 0–1, and propose the first 3–5 implementation steps. Then wait for my go-ahead.
```

---

## Follow-up prompts

**Start Stage 1:**
> Stage 0 is accepted. Propose Stage 1 (watchlists + Shopify catalogue tracker + change detection): draft migration, API routes, UI changes and tests. Apply the migration only to my dev Supabase project after I approve.

**First Zoomies snapshot:**
> Set up a watchlist with Zoomies (https://thezoomiesstore.in) as the focal brand and these competitors: <list>. Run only the free Shopify catalogue detection and snapshots, then show me the price, discount and assortment comparison. No paid runs.

**Ad pilot (needs approval):**
> Prepare the Ad Library actor pilot from 05 §3.2: 3–4 actors, 2 brands, country IN, active ads, ≤20 ads each. Show me the exact inputs and estimated cost, then wait for approval.

**Teardown:**
> Generate the Zoomies teardown report. Leave "My recommendations" empty for me to write, and list every caveat and cost at the top.
