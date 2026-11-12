# Getting Started

Requirements: **Node 22** and npm. No Docker: local Postgres runs with `prisma dev`.

```bash
git clone https://github.com/fsemilia/order-hub && cd order-hub
npm install
cp .env.example .env          # BETTER_AUTH_SECRET and STORE_SECRETS_KEY: openssl rand -base64 32

npm run db:dev                # local Postgres → DATABASE_URL in .env
npx prisma migrate deploy     # create the tables
npm run db:seed               # demo store: 160 Brazilian customers, orders, abandoned carts + demo user
npm run dev                   # http://localhost:3000
```

Demo login: `demo@orderhub.dev` / the `DEMO_PASSWORD` value in `.env`.

To try the AI agent, paste your own Anthropic API key on the agent page. To use a server key instead, set `ANTHROPIC_API_KEY` and add your login email to `AGENT_OWNER_EMAILS` in `.env` (the demo user never uses the server key).

Send a signed webhook to the local server:

```bash
npm run webhook:send                                                    # orders/create
npm run webhook:send -- --topic checkouts/create --fixture tests/fixtures/checkouts-create.json
```

## Quality gates

| Command | What it runs |
|---|---|
| `npm run check` | lint, typecheck, Prettier, unit tests, trilingual docs parity |
| `npm run test:integration` | webhook pipeline and CRM queries against a real Postgres (`npm run db:test:start`) |
| `npm run test:e2e` | Playwright: login, dashboard, orders, customers, carts, stores, language switch |

The same suites run on every pull request; `main` is protected and accepts only PRs with all checks green.

## Conventions

- Conventional Commits, small PRs, descriptive merge titles (they become the Vercel deploy title).
- Money is `Decimal(12,2)` in the database and integer cents in code — never floats.
- Every query is scoped by `storeId`; authorization happens next to the data.
- Every user-facing string exists in en, pt-BR and it; every doc change updates all three languages.

More: [README](https://github.com/fsemilia/order-hub/blob/main/README.md) · [deploy guide](https://github.com/fsemilia/order-hub/blob/main/docs/en/deploy.md)
