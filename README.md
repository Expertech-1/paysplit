# PaySplit

PaySplit splits a salary the moment it lands: users set rules once (fixed amounts or percentages
to wallets and beneficiaries), and every pay-in is divided and paid out automatically, with a
double-entry ledger behind every kobo.

Built for the Talent Nation Full Stack assessment. Web only.

## Live

| What    | URL                                                                                 |
| ------- | ----------------------------------------------------------------------------------- |
| Web app | [paysplit-web-iota.vercel.app](https://paysplit-web-iota.vercel.app)                 |
| API     | [paysplit-api-r858.onrender.com](https://paysplit-api-r858.onrender.com/health)      |

The API runs on Render's free plan. If it has been idle, the first request can take up to a
minute while it wakes.

## Repositories

| Repository                                                      | What it holds                                                              |
| --------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [paysplit-web](https://github.com/Expertech-1/paysplit-web)     | Next.js 16 (App Router) web app: onboarding, dashboard, rules, admin       |
| [paysplit-api](https://github.com/Expertech-1/paysplit-api)     | Express 5 API: auth, KYC, ledger, split engine, transfers, webhooks       |

## How it fits together

```
Browser ──HTTPS──▶ Next.js on Vercel ──server to server, Bearer token──▶ Express API on Render ──TLS──▶ Supabase Postgres
                  (httpOnly cookies,                                     (auth, ledger, split engine)     (database only)
                   CSP with nonce)
```

- **Auth** is built in the API: argon2id passwords, 15-minute EdDSA access tokens and rotating
  refresh tokens with reuse detection. The browser never sees a token; the web server keeps them
  in `__Host-` httpOnly, Secure, SameSite=Lax cookies.
- **Money** is integer kobo (`bigint`) with a currency on every record, split by basis points
  with floor rounding, and recorded in an append-only double-entry ledger that the database
  itself keeps balanced.
- **Supabase** is used only as Postgres: the Data API is off, RLS is on, and the API connects as
  a least-privilege role over CA-verified TLS.
- **Deploys**: CI (lint, typecheck, tests, build, CodeQL, gitleaks) must pass; the API's CI then
  migrates the database before Render deploys. Details in each repository's
  `docs/DEPLOYMENT.md`.

## Status

In progress. Auth and the ledger foundation are live; KYC, wallets, beneficiaries, split rules
and payments are next. The demo video and the tool-choice write-up will be linked here.
