# Context pack — D2C competitive-intelligence engine (built on Scoutwise)

**Prepared:** 1 December 2026, from a direct read of the Scoutwise repo (`main` @ `2f452f3`) and the owner's product discussion.
**Audience:** Claude Code, or any engineer building the product.

## The one thing to understand first

The goal is a **new product**: a reusable competitive-intelligence engine for D2C brands (price and assortment tracking, ad intelligence, ad concepts, teardown reports, weekly digests). **Scoutwise is the codebase we build on.** Its auth, storage, Apify integration and cost controls are reused; its search-phrase research flow becomes one feature among several.

## How to install this pack

```
CLAUDE.md          -> repo root (Claude Code loads it automatically)
docs/context/*.md  -> docs/context/
```

Keep the existing `README.md` and `CONTEXT.md` for Scoutwise history; update them as the product changes. Where they disagree with this pack, this pack is newer.

## Reading order

| # | File | Read it for |
|---|---|---|
| 1 | `01_product_and_goals.md` | What we're building, for whom, the feature layers, what it must never claim |
| 2 | `05_d2c_competitive_intel_spec.md` | **The main product spec**: sources, data model, analysis, AI layer, reports, digest |
| 3 | `02_current_state_audit.md` | The Scoutwise foundation as it exists today, and what to reuse |
| 4 | `03_known_issues.md` | Foundation defects, marked by whether the new product depends on them |
| 5 | `04_roadmap.md` | Build order with acceptance criteria |
| 6 | `06_guardrails.md` | Security, cost, data-honesty and scraping rules |
| 7 | `07_testing_and_verification.md` | Tests, manual scripts, definition of done |
| 8 | `08_decisions_and_open_questions.md` | Decisions made and questions for the owner |
| 9 | `09_kickoff_prompt.md` | The prompt to start a Claude Code session |

## Evidence labels

- **VERIFIED (1 Dec 2026):** checked by running code or reading it directly while preparing this pack.
- **REPORTED:** stated in Scoutwise's `CONTEXT.md` or by the owner; not re-checked.
- **UNVERIFIED:** not yet shown to work end to end.
- **PROPOSED:** recommendation; needs owner approval.
