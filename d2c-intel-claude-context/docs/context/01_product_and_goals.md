# 01 — Product and goals

## One-line description

Point it at a D2C brand and its competitors; it tracks their prices, products and ads, explains what changed and what's working, and suggests what the brand could do next — with every claim tied to evidence.

Working name: undecided (see `08`). Scoutwise is the codebase name.

## Who it is for

1. **The owner, as a job-search weapon.** When a D2C / consumer startup comes to campus (e.g. Zoomies), he sets up a watchlist in about half a day and produces a teardown plus concepts that show he can do Founder's Office / growth / strategy work with AI from day one.
2. **D2C founders and growth teams** (later, if there's pull): ongoing competitor monitoring and a weekly digest without a research analyst.
3. **Hiring managers reading the portfolio:** evidence of product thinking, cost discipline, honest data handling, and AI that is measured rather than hand-waved.

## Feature layers

| Layer | What the user gets | Data source | Build order |
|---|---|---|---|
| 1. Price & assortment tracker | Catalogue per brand: products, variants, price, MRP, discount, pack size, stock, launch date; compared across brands; changes over time | Public Shopify catalogues (free); existing marketplace actors for non-Shopify brands | First |
| 2. Comparison views | Unit price (₹/kg, ₹/unit), price bands, discount depth, assortment gaps, launch velocity, bundles/trial packs | Derived from layer 1 | Second |
| 3. Ad intelligence | Active ads per brand, running duration, hook/offer/format mix, landing pages | Meta Ad Library via an Apify actor | Third |
| 4. AI layer | Ad classification (with evals), grounded insights citing evidence, 10 ad concepts for the focal brand | LLM via existing provider router | Fourth |
| 5. Teardown report | Shareable page: caveats, data sections, insights, concepts, required "My recommendations" | Layers 1–4 | Fifth |
| 6. Weekly digest | Email of competitor changes since last snapshot | Scheduled snapshots + diffs | Sixth |
| 7. Later | Customer-review mining, marketplace presence and sponsored share, Instagram/YouTube cadence, AI ad mockups | Additional actors | After the above |

The existing Scoutwise flow (brief → search phrases → marketplace scan) stays as a "category scan" feature and feeds layer 1 for brands not on Shopify.

## The core loop

1. Create a watchlist: focal brand + competitors (the user chooses competitors; the app never invents them).
2. Detect sources per brand (Shopify feed found or not; Ad Library page; marketplace phrases).
3. See a cost estimate; run a snapshot (free sources first; paid ones need a budget).
4. Review comparisons, ads, changes.
5. Generate a teardown; write "My recommendations"; share.
6. Optionally schedule weekly snapshots and a digest.

## Principles

- **Reusable engine, custom insight.** Setup is generic; the final recommendations are written by a person for that company.
- **Free before paid.** Shopify catalogues cost nothing; run them first and only then spend on ads or marketplaces.
- **Deterministic before AI.** Numbers come from code; the LLM classifies and explains, always citing evidence.
- **Honest about limits** (below), and visible about cost on every run.

## What it must never claim

| Never say | Say instead |
|---|---|
| "This ad is their best performer" | "Running since D (N days). Long-running ads often, not always, indicate performance." |
| Ad spend, reach or ROAS for Indian ads | "Not available in the Ad Library for this ad." |
| "Competitor X's sales are…" | Only observed catalogue, price, stock and ad facts |
| "Available in locality Y" | "Scanned with locality Y as input; serviceability not verified" |
| "This run will cost $Z" | "Estimated $Z (buffered); actual charges can differ" |
| An AI insight without evidence | Insight + cited rows/ads + confidence |
| Invented competitors or prices | Leave empty; ask the user |

## Success criteria

- A Zoomies teardown produced end to end from the product, with sources, costs and caveats, good enough to send to the founder.
- Setting up a new company takes ≤ half a day; free catalogue snapshot runs in minutes.
- Weekly digest runs for one watchlist without manual steps (after approval of the scheduling design).
- Clean repo, passing tests, README a hiring manager can follow.
