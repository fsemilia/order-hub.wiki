# Shopify Integration

Order Hub pins Shopify API version **2026-10**.

## Connect a store (store webhooks)

1. In Order Hub → **Stores**, add the shop domain (`*.myshopify.com`), its currency and the webhook signing secret (Shopify admin → Settings → Notifications → Webhooks, bottom of the page).
2. In Shopify, create JSON webhooks pointing to `https://<your-deployment>/api/webhooks/shopify` for:
   `orders/create`, `orders/updated`, `orders/paid`, `orders/cancelled`, `customers/create`, `customers/update`, `checkouts/create`, `checkouts/update`.
3. Place an order: it appears on the **Orders** page within seconds.

## Populate a development store

```bash
shopify store auth --store <shop>.myshopify.com --scopes ...   # once (see the setup guide)
npm run shopify:populate -- --store <shop>.myshopify.com      # products, customers, orders
SHOPIFY_STOREFRONT_PASSWORD='…' npm run shopify:abandon -- --store <shop>.myshopify.com --count 6
```

Good to know:

- Development stores accept 5 new orders per minute.
- With a CLI (online) token, orders are created as completed draft orders, dated today.
- On a password-protected development store, a cart's recovery link lands on the home page until the storefront password has been entered; open the link again afterwards.

Full guide, scopes and troubleshooting: [shopify-setup.md](https://github.com/fsemilia/order-hub/blob/main/docs/en/shopify-setup.md) ([pt-BR](https://github.com/fsemilia/order-hub/blob/main/docs/pt-BR/shopify-setup.md), [it](https://github.com/fsemilia/order-hub/blob/main/docs/it/shopify-setup.md)).
