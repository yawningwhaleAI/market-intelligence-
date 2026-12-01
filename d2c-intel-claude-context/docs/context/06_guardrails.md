# 06 — Guardrails

These apply to every change. If a task seems to require breaking one, stop and ask the owner.

## Secrets and credentials

- Never ask the owner to paste secrets into chat. If a value is needed, tell them which variable name to set in `.env` (local) or the Vercel dashboard (production).
- Never print, log, echo or commit `.env` contents, Supabase keys, Apify tokens, AI provider keys or `SCOUTWISE_CREDENTIAL_ENCRYPTION_KEY`. Don't `cat .env`. To check a variable is set, test presence only (e.g. `bool(os.getenv(...))`).
- The app uses the Supabase **publishable/anon key + the user's JWT**. Never introduce a service-role key into the web app. If a future feature (e.g. scheduled digests) seems to need elevated access, write up options and ask.
- Apify tokens are user-owned, validated, AES-GCM encrypted (`v1.` format), and only decrypted server-side at the moment of use. Never return them to the browser. Never fall back to a server-wide `APIFY_TOKEN` in the web app (the legacy CLI helpers do this; keep them out of the request path).
- Error messages and logs must not include tokens, cookies or full request payloads.

## Approval gates (ask, then wait for a clear yes)

| Action | Why |
|---|---|
| `git push`, opening PRs, force operations | Owner reviews first |
| Vercel deploy or env changes | Production impact |
| Applying migrations to the live Supabase project | Irreversible schema changes |
| Any paid Apify run, including tests | Real money; state platforms, phrases, localities, depth and buffered estimate first |
| Deleting data, tables or files outside the change | Irreversible |
| Adding a dependency or changing stack | Architecture is deliberate |

Local commits on a feature branch are fine. Running the unit tests is fine.

## Cost guardrails

- Every scan or snapshot goes through an estimate and the spend cap (min of user budget and `SCOUTWISE_DEFAULT_RUN_CAP_USD`, default $5).
- Unknown or zero measured cost = "unknown", priced conservatively, never shown as free.
- Idempotency keys on every paid launch; a timed-out POST to start an actor is never blindly retried (it may have started a paid run).
- Show estimate and actual side by side; never present an estimate as a quote.

## Data honesty

- Suggestions are research prompts, not demand evidence.
- Amazon and Flipkart are national scope. Locality inputs are not verified serviceability or dark-store density.
- Ad Library: running duration is a proxy for performance, not proof; spend/impressions usually not available for Indian ads.
- AI-written insights must cite stored evidence and carry a confidence label; numbers in text must match computed tables.
- Missing fields stay null. Never fabricate a brand, price, rating or competitor.

## Scraping and privacy

- Public pages only; no logins, no CAPTCHA bypass, no paywall circumvention (already in `actors.yaml` guardrails).
- Polite rates for direct requests (≥2 s per domain, respect 429 and robots disallow), clear User-Agent, page caps.
- Do not collect personal data of customers or reviewers beyond what is needed (no names/phone numbers in reports).
- Store raw payloads only in the user's own RLS-protected rows.

## Code conventions

- Keep FastAPI + vanilla JS + YAML config + Supabase REST. Match existing style (type hints, small functions, explicit error messages for users).
- New config goes in `backend/config/*.yaml`, documented inline with date and source, as `actors.yaml` does.
- Every backend change ships with unit tests; external calls mocked.
- Escape all user/actor-provided strings in the frontend (`esc()` helper exists in `app.js`).
