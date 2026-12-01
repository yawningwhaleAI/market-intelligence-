# 07 — Testing and verification

## Automated tests

Current state (1 Dec 2026): 11 tests in `tests/` (API, pricing, discovery, credentials, AI providers). They do **not** run with the README command; see ISSUE-01. After Stage 0:

```bash
python -m unittest discover -s tests -p "test_*.py"
```

Rules
- Mock every external call (Supabase, Apify, OpenRouter, Gemini). No test may hit the network or spend money.
- Fixtures for actor outputs live in `tests/fixtures/<platform>_item.json` (one real, scrubbed item per actor, captured on the first approved live run).
- Add a test for every bug fixed and every new branch of logic.

Tests to add (by stage)
- Stage 0: import smoke test for `index.app`.
- Stage 0: auth error mapping; session refresh with expired access + valid refresh; refresh failure clears cookies; plan ownership (404 for another user's id) with mocked PostgREST.
- Stage 0: estimate expected results == job limits for every platform; zero-cost actor priced as unknown; paginated dataset import resumes from stored offset; existing scan behaviour unchanged after the run-machinery refactor.
- Stage 1: Shopify pagination and diff tests.
- Stage 2: pack-size/unit-price parser table tests; brand alias canonicalisation; CSV export encoding. Stage 3: ad mapping tests from fixtures. Stage 4: ad classifier eval harness; insight grounding test; concept output schema validation.

## Manual verification scripts

Run locally (`uvicorn index:app --reload --port 8000`; if the owner uses port 8003, use that and the matching `SCOUTWISE_SITE_URL`). Record results (pass/fail + notes) in the session summary.

### A. Auth and return journey (Stage 0)
1. Supabase dashboard (owner does this): Redirect URLs include `http://127.0.0.1:<port>/auth/callback`.
2. Sign up with a fresh email → UI says confirmation required.
3. Click the email link → lands on `/auth/callback` → toast "Email confirmed" → signed in.
4. Create a plan, fill the brief, pick phrases/platforms/localities. Watch the save indicator.
5. Hard refresh → plan and step restored.
6. Sign out → sign in → plan list shows the plan with correct status and last update.
7. Open the plan → exact step and selections restored.
8. Wait past access-token expiry (or shorten in test) → next action still works or prompts sign-in without losing the draft.

### B. RLS isolation
1. Create users A and B. As A, create a plan and note its id.
2. As B (B's cookie), `GET /api/plans/{A's id}` → 404; `PUT` → 404; list → A's plan absent.
3. Repeat for `/api/scans/{id}`.

### C. Free Shopify snapshot (Stage 1, no approval needed beyond polite fetching)
1. Create a watchlist: Zoomies (https://thezoomiesstore.in) + competitors the owner provides.
2. Run catalogue detection → each brand reports found / not found.
3. Run a snapshot → variant counts per brand equal the live `products.json` totals.
4. Spot-check 5 variants per brand: price, MRP (`compare_at_price`), availability.
5. Run again later → changes listed match what actually changed.

### D. Low-cost paid run (owner approval required)
1. Show the owner: platforms, 1 phrase, 1 locality, depth 5–10, buffered estimate. Wait for yes.
2. Launch. Close the tab. Reopen the scan later → status refreshes, items import.
3. Compare: DB item count vs Apify dataset count per run; estimate vs `usageTotalUsd`.
4. Spot-check 5 rows per platform against the live listing (price, MRP, pack size).
5. Re-launch with the same idempotency key → returns the same scan, no new Apify runs.

### E. Production smoke test (after approved deploy)
`/api/health`; signup + confirm on production URL; create plan; estimate; (optional, approved) tiny scan; sign out/in.

## Definition of done (every task)

- [ ] Code change is minimal and matches existing patterns.
- [ ] Tests added/updated; full suite passes; command and result included in the summary.
- [ ] Manual checks relevant to the change run, or explicitly listed as not yet run.
- [ ] Docs (`README.md`, `CONTEXT.md`, this pack) updated where behaviour changed.
- [ ] No secrets in diff (`git diff` reviewed); `.env` untouched in Git.
- [ ] Summary states what is VERIFIED vs UNVERIFIED.
- [ ] Nothing pushed or deployed without approval.
