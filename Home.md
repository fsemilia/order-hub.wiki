# Order Hub

**Shopify → CRM with an AI retention agent.** Order Hub receives orders, customers and checkouts from one or more Shopify stores through signed webhooks, stores them in PostgreSQL, computes each customer's CRM metrics (LTV, average order value, segment) and offers a read-only AI agent that answers retention questions with drafts for human review.

| | |
|---|---|
| **Live demo** | https://order-hub-lime.vercel.app (demo data; credentials on request) |
| **Current version** | [v1.0.0](https://github.com/fsemilia/order-hub/releases/tag/v1.0.0) + unreleased changes on `main` · [Changelog](https://github.com/fsemilia/order-hub/blob/main/CHANGELOG.md) |
| **Stack** | Next.js 16 · React 19 · TypeScript strict · Prisma 7 · PostgreSQL (Supabase) · Better Auth · Claude (Anthropic SDK) · Vercel |
| **Languages** | UI and documentation in English, Português (pt-BR) and Italiano |

## What it does

- **Live orders** from Shopify webhooks, with status filter, search and a 15-second live refresh.
- **Customer CRM**: LTV, average order value, order count and segments (new, returning, at risk, no purchases) derived at query time.
- **Abandoned carts** from `checkouts/*` webhooks, with the Shopify recovery link.
- **Retention agent**: Claude with four read-only tools; it sees first names and internal ids only (LGPD). Each user brings their own Anthropic API key (stored encrypted); the server key is reserved for the owners.
- **Multiple stores** with per-store encrypted webhook secrets, plus a seeded demo store.

## Wiki pages

- [[Getting Started]] — run it locally, seed the demo, send a signed webhook.
- [[Architecture]] — the life of a webhook, data model, security and rendering.
- [[Shopify Integration]] — connect a real store and populate it with test data.
- [[Roadmap]] — what comes next, mapped to the documented limitations.

## Source of truth

The wiki is an overview. The detailed, versioned documentation lives in the repository and is kept identical in three languages:

| Topic | English | Português | Italiano |
|---|---|---|---|
| Architecture | [architecture.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/architecture.md) | [architecture.md](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/architecture.md) | [architecture.md](https://github.com/fsemilia/order-hub/blob/main/docs/it/architecture.md) |
| Shopify setup | [shopify-setup.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/shopify-setup.md) | [shopify-setup.md](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/shopify-setup.md) | [shopify-setup.md](https://github.com/fsemilia/order-hub/blob/main/docs/it/shopify-setup.md) |
| Deploy | [deploy.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/deploy.md) | [deploy.md](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/deploy.md) | [deploy.md](https://github.com/fsemilia/order-hub/blob/main/docs/it/deploy.md) |
| AI agent | [agent.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/agent.md) | [agent.md](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/agent.md) | [agent.md](https://github.com/fsemilia/order-hub/blob/main/docs/it/agent.md) |
| Limitations | [limitations.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/limitations.md) | [limitations.md](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/limitations.md) | [limitations.md](https://github.com/fsemilia/order-hub/blob/main/docs/it/limitations.md) |
| Decisions (ADRs) | [adr/](https://github.com/fsemilia/order-hub/blob/main/docs/en/adr) | [adr/](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/adr) | [adr/](https://github.com/fsemilia/order-hub/blob/main/docs/it/adr) |
