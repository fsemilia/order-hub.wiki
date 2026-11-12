# Architecture

A single Next.js 16 application (App Router, Cache Components) deployed on Vercel (`gru1`, São Paulo) with Supabase Postgres in the same region. See [ADR 0001](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0001-nextjs-monolith.md) for why a monolith.

## Life of a webhook

1. `POST /api/webhooks/shopify` reads the **raw body**.
2. The store is resolved from `X-Shopify-Shop-Domain`; its secret is decrypted (AES-256-GCM) and the **HMAC** is verified. Unknown shop and bad signature both return 401.
3. One **database transaction**: insert the webhook id into the event log (duplicate → 200, nothing else happens), validate the payload with Zod, **upsert** the resource with a stale-update guard on `updated_at`, recompute the customer's aggregates from their orders.
4. Invalid payload → **422**, rolled back, so Shopify's retries can be replayed after a fix. Any other error → 500 and Shopify retries.

Details and status codes: [ADR 0003](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0003-webhook-processing.md).

## Data model

`Store` → `Customer`, `Order` (+ `OrderLineItem`), `Checkout`, `WebhookEvent`, `AgentRun`, `AgentCredential`. Every Shopify id is unique **per store** (`storeId + shopifyId`). Money is `Decimal(12,2)` ([ADR 0002](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0002-prisma-postgres-money.md)). Segments depend on "now", so they are derived at query time and never stored.

## Security and privacy

- Better Auth (email/password, optional GitHub), no public sign-up ([ADR 0004](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0004-better-auth.md)).
- `requireUser()` / `requireStoreContext()` run in every page, action and route that touches customer data; Server Actions validate input with Zod.
- Webhook secrets are encrypted at rest and never logged or returned.
- **LGPD**: `customers/redact` anonymizes the customer and their checkouts for good; the agent only sees first name + internal id.

## AI agent

Claude with four read-only tools (store overview, customer search, customer profile, abandoned checkouts) and an audit log of tokens and latency.

- **Bring your own key**: each user saves their own Anthropic API key on the agent page. It is encrypted (AES-256-GCM) in `agent_credentials`, never returned or logged; the UI shows only the last 4 characters.
- **Server key only for owners**: `ANTHROPIC_API_KEY` is used only by the emails in `AGENT_OWNER_EMAILS`, and only when they have no key of their own. The rolling 24-hour quota (`AGENT_DAILY_LIMIT`) applies only to runs on the server key.
- **Shared demo account**: its key is bound to the session and deleted at sign-out, so the next visitor never sees or uses it.

Details: [ADR 0005](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0005-ai-agent.md), [agent guide](https://github.com/fsemilia/order-hub/blob/main/docs/en/agent.md).

## Multi-store and languages

One installation, many stores, plus a demo store ([ADR 0006](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0006-multi-store.md)). UI in en / pt-BR / it with typed dictionaries and `Intl` formatting ([ADR 0007](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr/0007-i18n.md)).

Full document: [docs/en/architecture.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/architecture.md)
