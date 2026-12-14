---
name: fast-bundle
description: Use when building, styling, or troubleshooting Fast Bundle 2.0 product bundles on a Shopify store, a headless storefront, or Tapcart — bundle setup, the widget renderer and CSS, add-to-cart, and missing checkout discounts.
metadata:
  author: Fast Bundle
  version: "2.0"
---

# Fast Bundle 2.0

Fast Bundle 2.0 is a Shopify app for selling product bundles with automatic discounts. Shoppers pick the bundle in a widget on the product page; the discount applies at Shopify checkout.

Docs: https://docs.fastbundle.co. Install: https://apps.shopify.com/fast-bundle-product-bundles. Support: support@fastbundle.co.

## Key facts

- Bundles are created and edited in the Fast Bundle 2.0 admin in Shopify (a bundle type form, or the Bundle Engine), or by an AI agent through the MCP server at `https://platform.fastbundle.co/mcp`. See https://docs.fastbundle.co/ai-agents-mcp.
- A bundle is product sets, offers, tiers, conditions, and rewards. See https://docs.fastbundle.co/bundle-concepts.
- On a Shopify theme the **Bundles** app embed must be on.
- Checkout discounts only cart lines that carry the `__FB_ATC_UID` line-item property, and only while the automatic discount **FastBundle (DO NOT DELETE)** is Active.
- Code identifiers use the `nameless` prefix: `window.nameless`, `data-nameless-*` attributes.

## Tasks

| Task | Read |
| --- | --- |
| Set up the app and a first bundle | https://docs.fastbundle.co/getting-started |
| Write a widget renderer (JS) | https://docs.fastbundle.co/renderer-function, https://docs.fastbundle.co/renderer-view, https://docs.fastbundle.co/data-attributes |
| Style a widget (CSS) | https://docs.fastbundle.co/styling |
| Hook into add-to-cart | https://docs.fastbundle.co/plugin-hooks |
| Headless storefront or mobile app | https://docs.fastbundle.co/headless-bundles-api |
| Read bundles with the Storefront API | https://docs.fastbundle.co/shopify-graphql-api |
| Tapcart | https://docs.fastbundle.co/tapcart |
| Connect an AI agent to manage bundles (MCP) | https://docs.fastbundle.co/ai-agents-mcp |
| Fix a blank widget or missing discount | https://docs.fastbundle.co/troubleshooting |

## Rules for widget code

- Register once at the top level: `window.nameless.defineRenderer(fn, { viewVersion: 2 })`.
- Build the whole markup from `ctx.view` and call `ctx.paint(html)` once. Compute no prices, counts, or eligibility.
- No event listeners, `fetch`, or cart calls in the renderer; use `data-nameless-*` attributes.
- Print `Money.text`; wrap your own words in `ctx.t`; escape view strings.
- Root every CSS rule at `[data-nameless-widget]`.

## Headless

- Endpoints are under `https://my.fastbundle.co/headless/` and need `shop={store}.myshopify.com`.
- Prefer the embed (`/headless/embed` in an iframe): it prices the bundle and tags each line. Your page adds the lines to the cart, keeping their `attributes`, and replies `addToCartResult`.
