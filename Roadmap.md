# Roadmap

Every known limitation is documented with an id in [limitations.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/limitations.md). The roadmap picks the items with the highest impact; progress is tracked in the [Order Hub Roadmap](https://github.com/users/fsemilia/projects/2) board, where each item is a [roadmap issue](https://github.com/fsemilia/order-hub/issues?q=label%3Aroadmap).

## Next

| Item | Why | Limitation |
|---|---|---|
| Shopify public app with OAuth install | stores connect themselves, webhooks registered automatically | F1 |
| Historical backfill with bulk operations | real stores start with their full history | F3, D7 |
| Async webhook processing (queue + dead-letter) | absorb spikes, never time out | R1 |
| Password reset and email verification | basic account hygiene | A1 |
| Agent evaluation set in CI | catch prompt regressions | G1 |

## Later

| Item | Limitation |
|---|---|
| Roles and per-store permissions | A2, A5 |
| Staging database for preview deployments | A4 |
| Race-proof stale guard (`SELECT … FOR UPDATE`) | R2 |
| Push instead of polling for live pages | U5 |
| Link guest orders to customers by email | F6 |
| Margin-based LTV | F8 |
| Accessibility audit (axe in Playwright) | U3 |

## Released

- **Unreleased on `main`** — bring-your-own Anthropic key for the agent ([#26](https://github.com/fsemilia/order-hub/pull/26)); controls disabled until hydration and stable local E2E ([#27](https://github.com/fsemilia/order-hub/pull/27)); docs follow-up ([#28](https://github.com/fsemilia/order-hub/pull/28)); `minimatch` security fix for the linter, GHSA-g3hv-75wg-m249 ([#29](https://github.com/fsemilia/order-hub/pull/29)).
- **v1.0.0** (2026-11-11) — see the [changelog](https://github.com/fsemilia/order-hub/blob/main/CHANGELOG.md).
