# Cheryl's Caramels

A custom storefront for a small-batch caramel business in Oceanside, California, designed, built and launched solo as a paid client project. It replaced the shop's Squarespace site with a store that runs entirely from Square, the system the owner already uses at her market stand.

**Live:** [cherylscaramels.com](https://cherylscaramels.com)

![Cheryl's Caramels home page](.github/media/home.jpg)

### Highlights

- **26 checkout tampering attacks refused on the live site.** Fake prices, fake shipping and discount amounts, state and ZIP tricks, archived and market-only items, oversized carts and request floods were all rejected or ignored; Square always charged catalog prices and server-computed shipping.
- **Shipping priced by the customer's ZIP code** (its USPS zone from Oceanside) and order size, calibrated against the owner's real labels: a 27-tub box to Florida is charged $31.86 against a $22.58 UPS label plus a $1.98 box. The address is locked into the Square order, so shipping can't be priced for one ZIP and sent to another.
- **Exactly one order alert per sale** even when Square sends three "payment completed" events in the same second, using a claim written with the order's version number.
- **Owner analytics dashboard in under 2 seconds** (down from 25) with sales, a conversion funnel, abandoned checkouts and product performance, excluding test orders and the owner's own visits.

**TypeScript · Next.js (vinext) on Cloudflare Workers · Square APIs · Cloudflare KV, Email and Web Analytics · Tailwind CSS · Vitest · Playwright**

## What it does

| | |
|---|---|
| ![Shop on a phone](.github/media/shop-phone.jpg) | ![Cart with a locked shipping address](.github/media/cart-address.jpg) |
| **Shop.** Products, photos, prices and stock come straight from Square. The owner turns a product on or off for the website by ticking one category in Square. | **Cart.** The shopper enters their address once; shipping updates as they type and is checked server-side before anything is charged. |

![Square's payment page charging the same shipping](.github/media/square-checkout.jpg)

**Checkout.** Square's hosted payment page charges exactly the cart's total, and has no address field to change: the address the shipping was priced for is the one on the order.

### Features

- **Storefront synced from Square:** catalog, variations, stock and photos, refreshed by signed webhooks about 5 to 15 seconds after a change in Square, with a cached snapshot so the site stays up if Square doesn't.
- **Checkout on Square payment links:** the browser sends only product ids and quantities; the server re-checks every line against live Square data and lets Square price the items. No card data ever touches the site.
- **Shipping by ZIP-code zone and order size** within the contiguous US (the limit California cottage food law sets), with very large orders routed to a custom quote, and a rate workbook (Python) that regenerates the table the site uses.
- **Bulk caramels by the pound** with a per-pound flavor picker limited to flavors in stock, carried through to Square, ShipStation and the owner's alert email.
- **Order alert emails** to the owner for every paid website order, with items, flavors, gift message and shipping address.
- **Newsletter:** signup with a one-time welcome discount code, an admin composer with photo upload and batch sending, signed one-click unsubscribe (RFC 8058), and 189 subscribers migrated from Squarespace.
- **Back-in-stock alerts** for sold-out products.
- **Custom order requests** (business and personal) with logo and photo uploads.
- **Admin area** with passwordless email sign-in: the analytics dashboard and the newsletter.
- **Migration:** old Squarespace URLs permanently redirect to their new pages.

## Architecture

```mermaid
flowchart LR
  shopper([Shopper]) --> worker[Cloudflare Worker: vinext app]
  worker <--> kv[(KV: catalog snapshot, subscribers, codes, counters)]
  worker -->|catalog, inventory, orders, payment links| square[Square APIs]
  shopper -->|pays on| checkout[Square hosted checkout]
  square -->|signed webhooks| worker
  worker -->|alerts, newsletters| email[Cloudflare Email]
  worker -->|visitor stats| analytics[Cloudflare Web Analytics]
  owner([Owner]) --> squareapp[Square app / Dashboard] --> square
  square --> shipstation[ShipStation labels]
```

Square is the single source of truth for products, prices, inventory, orders and payments. The site keeps no product database, only a cached snapshot in KV, so the owner never maintains two systems.

The full design (request flows, the checkout security model, shipping pricing, webhook handling and failure behavior) is in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Engineering highlights

- **Designed the checkout so the browser can't set a price.** Requests carry only variation ids, quantities, an address and a bulk flavor split; prices, shipping and discounts are computed on the server or by Square. Verified with 26 attacks against production plus two independent code reviews.
- **Worked around a Square constraint to lock the address.** Square payment links refuse a shipping fee unless their own page collects the address, which the shopper could then change. Shipping now travels as an order service charge with the shipment address already set, and the hosted page shows no address field.
- **Made webhook handling exactly-once under concurrency.** A KV "already sent" flag let three simultaneous deliveries all through; the fix claims each alert by writing order metadata with Square's optimistic-concurrency version, so only one delivery wins, and a failed send releases the claim for the retry.
- **Built the shipping table from carrier data.** USPS zone chart for the origin ZIP and the commercial Ground Advantage price table, with per-bracket box weights fitted to the owner's handwritten estimates and checked against real label costs; the workbook, CSV, JSON and the site's table all come from one script and are cross-checked to the cent.
- **Kept the numbers honest.** The dashboard de-duplicates repeat checkouts by the same shopper, hides test orders, excludes admin pages and signed-in admins from visitor counts, and labels exactly what each figure measures.
- **Hardened the forms around the store:** strict per-client rate limits, signed unsubscribe and sign-in tokens, upload type and size limits with safe serving headers, and no control characters reaching email headers.

## Testing

- **195 unit and integration tests** (Vitest), including a mocked Square API for checkout, webhook signature checks, concurrency of order alerts and ZIP-to-state validation for every city used in the rate table.
- **98 browser tests** (Playwright) across Chrome, Firefox, Safari and two phone sizes: the full purchase flow with address entry, porch pickup, stale and sold-out cart lines, API checks that client prices are ignored, keyboard and focus behavior, and a crawl confirming every internal link resolves.

## Notes

This is client work, so the source code is private. This repository documents what was built and how it is designed; I'm happy to walk through the code in an interview. Product photos and the Cheryl's Caramels name and branding belong to the business and are not licensed for reuse.
