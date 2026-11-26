# Baize – 8-ball pool (virtual coins only)

## What's here
- `baize-game.html` – the playable game. Open it in any browser. Vs-computer works anywhere; friend games only work inside claude.ai (they use its shared storage).
- `server/` – Node 22 + TypeScript server: accounts, matches, server-side physics and rules, virtual-coin wallet with escrowed stakes, forfeit/timeout handling.
- `server/migrations/` – PostgreSQL schema (core tables + ledger). Not yet wired to the server (the server stores data in memory).

## Run the server and tests
    cd server && npm install
    npm test                       # 59 tests
    node src/server.ts             # in memory unless DATABASE_URL is set (then Postgres, migrations run on boot)

## API (Bearer token unless marked open)
Open: GET /health, POST /auth/register, POST /auth/login (10/min/IP), POST /cash/webhook (signature-checked, off by default)
Account: POST /auth/logout, POST /auth/password, DELETE /me {password}, GET /me, GET /users/:name, GET /leaderboard
Wallet (virtual coins): GET /wallet, POST /wallet/daily
Friends: GET /friends, POST /friends/{request,accept,remove,block,unblock} {username}, GET /invites
Matches: POST /matches {stake, currency}, POST /matches/join {code}, GET /matches, GET /matches/:id,
         POST /matches/:id/shots {key,angle,power,cue?}, POST /matches/:id/forfeit, POST /matches/:id/invite {username}
Cash (disabled): GET /cash/status, POST /cash/limits, /cash/self-exclude, /cash/deposits

## Persistence
With DATABASE_URL set, the whole state is saved as one JSON snapshot after every change (src/persist.ts) and restored on boot.
This suits a small friends group. Normalised tables exist in migrations/ for the long-term move. Tested with an in-process
Postgres (PGlite); NOT yet tested against a hosted Postgres server.

## Real-money layer (DISABLED by default)
`src/cash.ts` + `migrations/003_cash.sql`. Separate pence ledger, Stripe-style signature checks, eligibility gates,
daily deposit limits (raises delayed 24h), self-exclusion, audit log, fee in integer pence. It never calls Stripe:
`PaymentProvider` defaults to "not configured". To enable you need ALL of: REAL_MONEY_ENABLED=true,
LICENCE_AND_PROVIDER_APPROVALS_CONFIRMED=true, STRIPE_WEBHOOK_SECRET, ALLOWED_COUNTRIES, a real provider,
and age/location verification (`markVerified` is server-side only). Do not enable without legal advice, a
gambling licence if required, and written provider approval.

## Deploy the server (you do this under your own account)
`server/Dockerfile`, `render.yaml` and `.env.example` are ready for Render, Railway or Fly.io. Health check: GET /health.
IMPORTANT: `baize-game.html` is NOT yet connected to this server (it uses claude.ai storage). The next job is a client that
signs in and plays through the API.

## Not built
Unity client, spin, sound, WebSockets (clients poll GET /matches/:id), password reset by email, admin dashboard,
DB roles/backups, withdrawals/payouts, real provider integration, age/ID verification provider.
Coins are virtual with no cash value.

## Hosting the server (you do this under your own account)
1. Put this folder in a GitHub repo.
2. On Render (or Railway / Fly.io), create a Web Service from the repo; `render.yaml` and `server/Dockerfile` are included.
3. Copy `.env.example` values into the host's environment settings. Set ALLOWED_ORIGIN to wherever the game page is hosted.
4. Check `https://<your-service>/health` returns {"ok":true}.
Important: the server currently keeps data in memory, so accounts and balances reset whenever it restarts or sleeps.
Wiring it to PostgreSQL (migrations are ready) must be done before real users rely on it.
The game page published on claude.ai cannot call an outside server; to use this server the page must be hosted by you.
