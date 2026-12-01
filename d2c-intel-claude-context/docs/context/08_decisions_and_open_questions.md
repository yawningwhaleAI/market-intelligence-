# 08 — Decisions and open questions

## Decisions already made

| # | Decision | Source |
|---|---|---|
| D0 | The product is a reusable D2C competitive-intelligence engine. Scoutwise is the foundation codebase; its category-scan flow stays as a feature | Owner, 1 Dec 2026 |
| D1 | Vanilla HTML/CSS/JS frontend, FastAPI backend, Supabase Auth/Postgres, Apify actors, Vercel | Scoutwise code + owner brief |
| D2 | Account-first: everything belongs to a signed-in user; RLS on all tables | Migrations |
| D3 | Users bring their own Apify token; AES-GCM encrypted; no server-wide token in the web app | `credentials.py` |
| D4 | No service-role key in the app | Scoutwise CONTEXT.md |
| D5 | AI: OpenRouter → Gemini → deterministic fallback; keys server-side | `ai_providers.py` |
| D6 | Paid sources chosen by small recorded pilots (cost + field scorecard), as done for marketplace actors on 29 Sep 2026 | `actors.yaml` |
| D7 | Estimates use measured cost × 1.5 buffer; cap = min(user budget, configured cap, default $5) | `pricing.py` |
| D8 | Free sources before paid: Shopify catalogues first, then ads, then marketplaces | This pack |
| D9 | Numbers from code, explanations from the LLM; every insight cites evidence | This pack |
| D10 | The user picks competitors; the app never invents them | This pack |
| D11 | Raw source payloads preserved next to normalized fields | Scoutwise pattern |

## Open questions for the owner

Ask when they block work; don't guess.

1. **Product name** for the engine (keep "Scoutwise", or a new name with Scoutwise as the category-scan feature)?
2. **Repo:** keep building in the Scoutwise repo (recommended: reuses auth, storage, Apify plumbing as-is), or start a new repo and copy the reusable modules?
3. **Supabase:** add the new tables to the existing Scoutwise project, or create a separate dev project first?
4. **Zoomies competitors:** which 3–6 brands should the first watchlist include?
5. **Ad Library pilot:** approve about $0.20 to compare 3–4 actors on 2 brands?
6. **Marketplace layer:** needed for the first Zoomies teardown, or after? (If yes, approve a small test run; Blinkit only works for Delhi NCR localities today.)
7. **Report sharing:** private only, or public share links for sending to founders?
8. **Scheduled digests:** which scheduler (Vercel Cron, Supabase scheduled functions, Apify schedules + webhook), and how should a background job act for a user without a service-role key (e.g. user-triggered refresh only at first)?
9. **AI mockups (Stage 7):** which image model/provider, and budget?
10. **Local port and production URL:** 8000 or 8003 locally; what production URL?

## Decision log

Append as decisions are made:

```
### YYYY-MM-DD — <short title>
Context: …
Decision: …
Alternatives considered: …
Consequences: …
```
