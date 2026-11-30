# Architecture

How the Cheryl's Caramels storefront is put together, and why. The source is private client work; this page describes the design.

## Goals that drive every decision

1. **Square is the only source of truth** for products, prices, variations, inventory, orders and payments. The site holds no product database.
2. **The owner works only in Square.** Adding, pricing, photographing or hiding a product needs no code change and no redeploy. Ticking one "Website" category in Square puts a product on the site.
3. **No card data touches the site.** Payment happens on Square's hosted checkout.
4. **The browser is never trusted with money.** It sends product ids, quantities and an address. Prices, shipping and discounts are worked out on the server or by Square.
5. **Little to maintain.** One developer and modest traffic, so every moving part needs a reason to exist.

## System diagram

```mermaid
flowchart LR
  shopper([Shopper]) -->|HTTPS| worker[Cloudflare Worker<br/>Next.js app via vinext]
  worker <-->|catalog snapshot, subscribers,<br/>discount codes, counters| kv[(Workers KV)]
  worker -->|catalog + inventory on cache miss,<br/>payment links, orders| square[Square APIs]
  shopper -->|pays on| checkout[Square hosted checkout]
  square -->|signed webhooks| worker
  worker -->|order alerts, newsletters| email[Amazon SES]
  worker -->|visitor counts| analytics[Cloudflare Web Analytics]
  owner([Owner]) --> squareapp[Square app / Dashboard] --> square
  square --> shipstation[ShipStation labels]
```

## Components and why each exists

| Component | Purpose | Why not something else |
|---|---|---|
| **Next.js on Cloudflare Workers (vinext)** | Server-rendered pages and API routes at the edge | Cloudflare's recommended path for Next.js on Workers. The app uses mainstream Next.js APIs only, so moving to another adapter changes config, not pages. |
| **Workers KV** | Last good catalog snapshot, newsletter list, discount codes, rate-limit and stats counters | Global and simple. One webhook invalidates the snapshot everywhere. Nothing here needs a relational database. |
| **Square Catalog, Inventory, Checkout and Orders APIs** | Products, stock, payment links, orders | Square is already the business's system of record at its market stand. |
| **Square webhooks** | Catalog and inventory changes mark the snapshot stale; paid orders trigger the owner's alert | Edits in Square show on the site within seconds instead of waiting for a cache timeout. |
| **Amazon SES** | Order alerts, sign-in links, welcome codes, newsletters | Moved off the shared Cloudflare Email daily cap; Cloudflare Email stays as the fallback for transactional mail. |
| **Cloudflare Web Analytics** | Privacy-friendly visitor counts for the owner's dashboard | Cookie-free, so no consent banner, and readable through Cloudflare's GraphQL API. |

Deliberately left out: a product database (Square has it), image storage (Square's CDN serves product photos), queues and Durable Objects (no long-running background work), and card handling of any kind.

## Request flows

### Browsing

Pages read the catalog from a KV snapshot. A snapshot under 10 minutes old that no webhook has marked stale is served as is. Otherwise the Worker refetches from Square, maps it into storefront products and writes it back. If Square is down, the last good snapshot keeps the shop up; only with no snapshot at all does the shopper see an error page.

Mapping Square data into the storefront is a pure function with explicit rules: archived, hidden or location-less items are left out, stock comes from Square's counts and sold-out flags, descriptions are reduced to plain text so no merchant HTML is rendered, and a "Featured" category drives the homepage.

### Cart

The cart lives in the browser and syncs across tabs. Each change sends product ids and quantities to the server, which answers with current names, prices and any problems (sold out, too many, no longer listed) so they show before checkout. The shopper enters the shipping address in the cart, and the shipping price updates from the ZIP code as they type.

### Checkout

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Worker
  participant S as Square
  B->>W: product ids, quantities, address, optional code
  W->>W: rate limit, validate shape, check ZIP matches state
  W->>S: fetch live items and stock (uncached)
  W->>W: compute shipping from ZIP zone and item count, check the code
  W->>S: create payment link: catalog items, shipping charge, locked address, discount
  S-->>W: hosted checkout URL
  W-->>B: redirect to Square
  B->>S: pays on Square's page
  S->>W: signed payment webhook
  W->>W: claim the order once, email the owner
```

1. The browser sends only product ids, quantities, an address, a bulk flavor split and an optional discount code. Any price it sends is ignored.
2. The Worker re-checks every line against live Square data, uncached, and refuses missing, hidden or sold-out items with a clear message the cart can show.
3. Square prices the items from its own catalog. Shipping is computed on the server.
4. **The address is locked.** Square's payment links refuse a shipping fee unless Square's own page collects the address, and the shopper could then change it to somewhere more expensive. Instead, shipping is added as an order service charge, the shipment address is set on the order, and Square's page shows no address field. The state shipping was priced for is also recorded on the order, so the owner's alert flags any mismatch.
5. Only an https Square checkout URL is ever followed.

### Webhooks and order alerts

Every webhook is verified with Square's HMAC signature using a constant-time compare, and the body size is capped. Catalog and inventory events mark the snapshot stale, which is safe to repeat.

Square can send several "payment completed" events for one order in the same second. A simple "already sent" flag in KV let all three through, because KV is eventually consistent. The fix claims each order by writing metadata to the Square order with its version number: Square accepts exactly one writer and rejects the rest, so the owner gets exactly one alert. If sending the email fails, the claim is released for Square's retry.

## Shipping pricing

The owner can legally ship only within the contiguous United States (California cottage food law), so Alaska, Hawaii and international addresses are refused with that reason.

- **Zone:** the destination ZIP's USPS zone from the shop's ZIP, taken from the USPS zone chart. Without a ZIP, the state's typical zone applies, and a ZIP can only lower a price below the state's, never raise it.
- **Size:** the order's item count falls into one of six brackets, each with a box weight. Bulk bags count by weight.
- **Price:** USPS Ground Advantage commercial rates for that zone and weight. The owner ships UPS Ground Saver, which costs less, so the gap covers boxes and packing time. Checked against real labels: a 27-tub box to Florida is charged $31.86 against a $22.58 UPS label plus a $1.98 box.
- Orders over 27 items go to a custom quote.

One script generates the rate workbook, a CSV, a JSON export and the table the site uses, and tests cross-check them to the cent.

## Discounts and newsletter

- Signing up through the welcome pop-up issues a single-use code, emailed to the address (which also proves the address is real). One code per inbox: Gmail dots and plus-aliases are counted as the same inbox.
- Codes are random, typed by hand, and guessing is rate limited. A code is checked again at checkout, recorded on the Square order, and marked used only when that order is paid. Starting a checkout with a code closes any other unpaid checkout holding the same code.
- Newsletters send in small batches with progress saved after each one, so a closed tab resumes where it stopped and nobody gets two copies. Every email carries a signed one-click unsubscribe link (RFC 8058) and the postal address the law requires.

## Admin area

Sign-in is passwordless: an allowed address gets a signed link that lasts 20 minutes, which sets a signed session cookie. Every state-changing admin request must also come from the site's own origin.

The analytics dashboard combines Square website orders, add-to-cart counts and Cloudflare visitor counts. To keep the numbers honest it de-duplicates repeat checkouts by the same shopper, hides test orders, and leaves admin pages and signed-in admins out of visitor counts. Reads run in parallel batches, which cut the page load from 25 seconds to under 2.

## Security model

| Threat | Defense |
|---|---|
| Changing prices in the browser | Square prices catalog items itself; the browser's prices are never sent on |
| Faking shipping or discount amounts | Both computed on the server; only a code string is accepted, then looked up |
| Pricing shipping for one address and shipping to another | Address locked onto the Square order; Square's page has no address field |
| Hidden, archived or market-only items | Live Square check at checkout refuses anything not listed for the website |
| Code guessing and request floods | Strict per-client rate limits on checkout, codes, sign-up and sign-in |
| Forged webhooks | HMAC signature check before anything runs |
| Forged admin actions | Signed short-lived tokens, plus an origin check on every change |
| Email header injection | Control characters stripped from names and other single-line fields before they reach an email |

These were tested with 26 tampering attacks against the live site, all refused, plus two independent code reviews.

## Failure behavior

| Situation | What happens |
|---|---|
| Square outage or rate limit | One retry, then the last good catalog snapshot is served; checkout shows a friendly "try again" |
| Price changed after adding to cart | The cart shows the new price; Square charges the current one |
| Item sold out after adding to cart | Flagged in the cart; checkout blocked until it is removed |
| Webhook missed | The 10-minute cache lifetime bounds how stale the shop can get |
| Shopper abandons Square checkout | The cart is untouched; it clears only after a successful payment |
| Email sending limit reached mid-newsletter | The send pauses; pressing Continue the next day picks up where it stopped |

## Testing

- **195 unit and integration tests** (Vitest), including a mocked Square API for checkout, webhook signatures, concurrent order alerts and ZIP-to-state checks.
- **98 browser tests** (Playwright) across Chrome, Firefox, Safari and two phone sizes, including API checks that client prices are ignored and a crawl confirming every internal link resolves.
