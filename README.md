# PaySplit

PaySplit splits a salary the moment it lands: users set rules once (fixed amounts or percentages
to wallets and beneficiaries), and every pay-in is divided and paid out automatically, with a
double-entry ledger behind every kobo.

Built for the Talent Nation Full Stack assessment. Web only.

> **Reviewers, start here:** [docs/REVIEWER_GUIDE.md](docs/REVIEWER_GUIDE.md) walks through the
> live app step by step: create your own account, then use a ready-made demo customer and admin
> (logins in the submission form) for the money flow. It takes about 20 minutes and needs no setup.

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

## Demo and write-up

- **Demo video (3–5 min):** _link to be added_
- **Reviewer guide:** [docs/REVIEWER_GUIDE.md](docs/REVIEWER_GUIDE.md)
- **Tool choices and why:** [docs/TOOL_CHOICES.md](docs/TOOL_CHOICES.md)

## What it does

| Area | What is built |
| --- | --- |
| Accounts | Sign up, email verification, sign in, password reset and change, sign out everywhere, new-sign-in email alert |
| KYC | BVN or NIN check plus a selfie liveness check with Prembly's sandbox. Unverified users can set up wallets, beneficiaries and rules but cannot move money |
| Salary account | A HePaid virtual account per verified user, opened with the BVN or NIN they verified (never stored). The API checks HePaid for pay-ins every minute, and each pay-in triggers the split |
| Wallets and beneficiaries | Savings wallets with targets and moves back to salary; beneficiaries checked by bank account lookup |
| Split rules | Fixed amounts and percentages in priority order, previewed and validated against income before they go live |
| Split engine | Runs automatically once per pay cycle when salary lands, and on Run Now. Beneficiary payouts go out as HePaid transfers that are safe to retry |
| History | Split history, filterable transaction history, per-transaction detail, PDF receipts and PDF or CSV statements |
| Settings | Profile, salary and transfer email preference, change password, sign out everywhere |
| Admin | Overview, users, salary payments, test pay-ins (sandbox) and the audit log |

## Run it locally

Each repository has its own setup steps. In short (Node 22, pnpm 10, Docker):

```bash
# API on http://localhost:4000
git clone https://github.com/Expertech-1/paysplit-api && cd paysplit-api
pnpm install && cp .env.example .env && pnpm keys:generate   # paste the keys into .env
pnpm db:test && pnpm db:migrate && pnpm dev

# Web on http://localhost:3000 (in another terminal)
git clone https://github.com/Expertech-1/paysplit-web && cd paysplit-web
pnpm install && cp .env.example .env.local                    # set API_URL=http://localhost:4000
pnpm dev
```

Sandbox keys (HePaid test, Prembly sandbox, ZeptoMail) go in the API's `.env`; the web app holds
no provider keys. Full details: [paysplit-api README](https://github.com/Expertech-1/paysplit-api#readme),
[paysplit-web README](https://github.com/Expertech-1/paysplit-web#readme).

## Known gaps

Kept honest so reviewers know what is and is not there:

- KYC accepts any valid sandbox BVN or NIN with a live selfie. In production it would also match
  name and date of birth to the profile, match the selfie to the ID photo, and allow one ID per
  account.
- Email covers verification, sign-in alerts, KYC result, salary received, transfers sent and
  failed. There is no in-app notification centre, monthly summary or upcoming-split email yet.
- No MFA and no self-service data export yet.
