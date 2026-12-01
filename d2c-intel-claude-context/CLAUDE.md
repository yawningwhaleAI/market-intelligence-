# CLAUDE.md — D2C competitive-intelligence engine (built on Scoutwise)

Read this file first, then `docs/context/README.md`.

## What we are building

A **reusable competitive-intelligence engine for Indian D2C / consumer brands**. Point it at one brand plus 3–8 competitors and it produces:

1. **Price and assortment tracking** — catalogues, prices, MRP, discounts, pack sizes, launches and stock, compared across brands and refreshed on a schedule.
2. **Ad intelligence** — competitors' active Meta ads: hooks, offers, formats, how long each has run.
3. **New ad concepts** — ideas (and later, visual mockups) for the focal brand, grounded in what competitors are doing.
4. **A shareable teardown report** — data, AI insights that cite their evidence, and a human-written "My recommendations" section.
5. **A weekly change digest** — what each competitor changed since last week.
6. Later layers: customer-review mining, marketplace presence, content cadence.

Primary use: the owner (Aryan Singh) points it at D2C / consumer startups he applies to (first test case: Zoomies, https://thezoomiesstore.in) to show AI-native, founder's-office-style work. Secondary: it could become a product sold to D2C founders.

## What Scoutwise is to this project

Scoutwise (this repository's existing code) is the **foundation, not the goal**. It already has the hard plumbing: Supabase accounts with RLS, autosaving plans, user-owned encrypted Apify tokens, budgeted and idempotent Apify runs, marketplace actors for Blinkit, Zepto, Instamart, Amazon and Flipkart, cost estimation, and AI suggestions with a fallback. **Reuse and improve those pieces; don't rebuild them.** Fix foundation bugs only when the new product depends on them. The existing search-phrase research flow stays working but is no longer the centre of the product.

## Stack (keep it)

- Frontend: static HTML/CSS/vanilla JS in `public/` (no framework, no build step).
- Backend: Python FastAPI (`backend/api/`), Vercel entry `index.py`.
- Data/auth: Supabase Auth + Postgres via REST, RLS, user JWT only. Never a service-role key in the app.
- Collection: Apify actors (config in `backend/config/*.yaml`) + polite direct fetches of public Shopify catalogues.
- AI: existing provider router (OpenRouter → Gemini → deterministic fallback).

Ask before adding frameworks, dependencies or a build step.

## Non-negotiable rules

1. **Secrets:** never ask the owner to paste secrets into chat; never print, log or commit `.env`, keys or tokens. Credentials stay server-side.
2. **Approval gates:** no `git push`, deploy, live Supabase migration, or paid Apify run without explicit approval in the session.
3. **Verify before claiming:** label work VERIFIED or UNVERIFIED. Never say something works without running it.
4. **Honest data:** Ad Library shows which ads run and since when, not spend or results for most Indian ads. Amazon/Flipkart are national scope. Localities don't prove serviceability. Estimates aren't charges. AI insights must cite stored evidence. Never invent competitors, prices or metrics.
5. **Polite collection:** public pages only, no logins or CAPTCHA bypass, rate-limited direct requests.
6. **Small diffs with tests.**

## Commands

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn index:app --reload --port 8000
python -m unittest discover -s tests -p "test_*.py"   # broken today; fixing it is step 1 (ISSUE-01)
```

## Build order (details in docs/context/04_roadmap.md)

0. Foundation fixes the new product needs (tests run, auth return-journey works, cost estimates honest, dataset import complete).
1. Watchlists + free Shopify catalogue tracker + change detection.
2. Comparison views (unit price, assortment, launches, discounts).
3. Ad intelligence (actor chosen by a small paid pilot, with approval).
4. AI layer: ad classification with evals, grounded insights, ad concepts.
5. Teardown report.
6. Weekly digest.
7. Later layers (reviews, marketplace presence, mockups).

## Session start

Read the pack, inspect the code, then **summarise the current state and propose the first implementation steps before changing code.** Kickoff prompt: `docs/context/09_kickoff_prompt.md`.
