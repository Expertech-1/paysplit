# Tool choices

Every tool here is free to use, and every integration talks to a real provider sandbox. Nothing
is mocked in the deployed app.

## Languages and runtime

| Choice | Why |
| --- | --- |
| **TypeScript (strict), both repos** | One language across web and API, and the compiler catches whole classes of money and contract bugs before runtime. |
| **Node 22 LTS** | Current long-term support release; native `fetch`, stable ESM. |
| **pnpm** | Fast, strict installs with a lockfile CI can trust. |

## Backend (`paysplit-api`)

| Choice | Why |
| --- | --- |
| **Express 5** | Small, well known and stable. Express 5 handles async errors properly, so one error middleware covers every route. The interesting work is in the domain code, not the framework. |
| **Supabase Postgres (database only)** | Free, managed Postgres with backups. Postgres gives transactions, row locks, deferred constraint triggers and unique indexes, which the ledger and the once-per-cycle guard rely on. Supabase Auth and the Data API are off, so the database is reachable only through the API's least-privilege role, over CA-verified TLS, with row level security on. |
| **Drizzle ORM + drizzle-kit** | Type-safe, parameterised SQL that stays close to SQL, plus versioned migrations that CI applies before each deploy. |
| **Custom auth (argon2id, `jose` EdDSA JWTs, rotating refresh tokens)** | Full control over the session model a fintech needs: 15-minute access tokens, refresh tokens stored only as hashes and rotated on every use, reuse detection that revokes the session family, and immediate logout. argon2id is the current OWASP recommendation for password hashing. |
| **Zod 4 + zod-openapi** | One schema validates each request (unknown keys rejected) and generates the OpenAPI spec, so the contract can never drift from the code. |
| **Transactional outbox (Postgres)** | Emails, payment provider calls and transfer checks are written in the same transaction as the change that causes them, then delivered by a worker with retries, backoff and an idempotency key. Nothing is fire and forget, and no extra queue service is needed. |
| **pino** | Fast structured JSON logs, with redaction of tokens, passwords, identity numbers and account numbers. |
| **Sentry (free tier)** | Error tracking, configured never to collect bodies, headers or cookies. |
| **pdfkit + Noto Sans** | Receipts and statements as real PDFs generated on the server; Noto Sans renders `₦` and Yoruba letters that built-in PDF fonts cannot. |
| **helmet, express-rate-limit, CORS allowlist** | Standard hardening: security headers, rate limits on auth, KYC, Run Now, downloads and webhooks, and only the web app's origin allowed. |

## Frontend (`paysplit-web`)

| Choice | Why |
| --- | --- |
| **Next.js 16 (App Router), React 19** | Server Components and Server Actions let the web server hold the user's tokens and call the API server to server, so the browser never sees a token. `proxy.ts` refreshes sessions and sets a per-request nonce CSP. |
| **Tailwind CSS v4 + shadcn/ui (Radix)** | Design tokens from the Figma file drive the theme; Radix primitives give accessible dialogs, menus and focus handling out of the box. |
| **React Hook Form + Zod** | One schema per form, shared by the browser and the Server Action, with server errors shown on the matching field. |
| **TanStack Query v5** | Caching, loading and error states for client-side data. |
| **openapi-typescript** | The web client's types are generated from the API's spec, never copied by hand. |

## Providers (sandboxes)

| Choice | Why |
| --- | --- |
| **Prembly (sandbox)** for KYC | Nigerian provider with BVN, NIN and a liveness check in one free sandbox. It sits behind a `VerificationProvider` port with a country router, so another region's provider is a new adapter, not a rewrite. |
| **HePaid (test mode)** for payments | The gateway named in the brief (Monnify underneath). Virtual accounts for salary collection (opened with the user's verified BVN or NIN, which is passed through and never stored), transfers to Nigerian banks, bank account lookup, a hosted checkout for admin test pay-ins and HMAC-SHA256 signed webhooks. Candidates can't open the HePaid console to get a webhook signing secret, so the live API runs without webhooks and checks HePaid for pay-ins and transfer status on a schedule instead. Every write carries an idempotency key. It sits behind a `PaymentProvider` port; the split engine and ledger never import it. Paystack was used first and replaced when the brief changed. |
| **ZeptoMail** for email | The account issued with the brief. Sent over ZeptoMail's HTTPS API with the SMTP token, because Render's free plan blocks SMTP ports. The outbox delivers each email at least once with its message id in a header; ZeptoMail has no idempotency key, so a rare retry after a lost response can send twice. |

## Hosting and delivery

| Choice | Why |
| --- | --- |
| **Vercel (Hobby)** for the web app | First-class Next.js hosting, deployed from `main`, with functions in Frankfurt next to the API and database. |
| **Render (free)** for the API | Free Node hosting from a Blueprint (`render.yaml`) that deploys only after CI passes. It sleeps after 15 idle minutes, so a free uptime monitor pings `/health` every 5 minutes to keep it awake. |
| **GitHub Actions** | Lint, typecheck, unit and integration tests (against a real Postgres), build, Playwright end-to-end tests with axe accessibility checks, and database migrations before deploy. |
| **CodeQL, gitleaks, Dependabot** | Static security analysis, secret scanning and dependency updates on every repository, for free. |

## Testing

| Choice | Why |
| --- | --- |
| **Vitest** | Fast unit tests for the pure money, ledger and split-engine code, and component tests in the web app. |
| **Supertest + real Postgres** | Integration tests for what matters most: users cannot read each other's data, KYC gating, webhook idempotency, duplicate Run Now and transfer retries. |
| **Playwright + axe-core** | End-to-end checks of the built web app with an accessibility scan per page (WCAG 2.2 AA). |

## Design decisions worth calling out

- **Money is integer kobo (`bigint`) with a currency on every row.** Percentages are basis points
  and allocations round down; the leftover stays in the salary account, so a split can never
  create or lose a kobo.
- **Double-entry ledger enforced by the database.** Entries are insert-only, a deferred trigger
  rejects any transaction that does not sum to zero, and every balance is a sum of entries.
  Corrections are reversal transactions.
- **The pay cycle starts when salary lands, not on a calendar date.** A unique index allows one
  automatic split per user per Lagos month, so a retried webhook or a second pay-in can never
  double-run the split. Run Now only splits money that has not been split yet.
- **Transfers are idempotent.** Each payout's HePaid reference (and Idempotency-Key) is its own UUID; on a
  timeout or refusal the API verifies with HePaid before any retry, and a status never goes backwards.
- **Webhooks** are verified on the raw body, stored with a unique provider event id and processed
  by the outbox worker, so the same event twice changes nothing. Pay-ins found by polling go through
  the same idempotent path.
