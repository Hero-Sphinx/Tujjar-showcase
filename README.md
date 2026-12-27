# Tujjār (تُجّار)

**A marketplace for verified Muslim-owned shops, run by the Sunnah's trading rules.** Every price is the real price, every halal claim has its certificate, and nothing is sold that isn't on the shelf. One buyer payment is split into a payout for each shop through Stripe Connect, and a payout or refund can never be sent twice.

Built by **Abdullahi Salami** · [LinkedIn](https://www.linkedin.com/in/abdullahi-salami-4a8788218) · [Portfolio](https://abdullahi-portfolio-hhpp.vercel.app) · [GitHub](https://github.com/Hero-Sphinx)

> The product's source code is private, because Tujjār is a real business. This repository shows how it is built: the design, the money safety and how it is tested. Code access can be arranged for interviews.

![Storefront](screenshots/storefront.png)

## What it does

| For | What they get |
|---|---|
| **Buyers** | Search and categories, product pages with shipping and returns up front, one cart across many shops, card checkout, order tracking |
| **Sellers** | A dashboard for listings, photos, halal certificates, orders, payouts and shop terms, plus a setup checklist. Tujjār keeps 8% of the item price; each shop pays its share of the card fee, read from Stripe's balance transaction and split across the shops in an order |
| **Admin** | Shop applications, certificate checks, listing takedowns, commission, refunds, and payouts or refunds that need a second look |

Sign-in is by magic link. Payments run in Stripe test mode.

| Product page | Seller dashboard |
|---|---|
| ![Product](screenshots/product.png) | ![Seller dashboard](screenshots/seller-dashboard.png) |

| Admin | Mobile |
|---|---|
| ![Admin](screenshots/admin.png) | <img src="screenshots/mobile-storefront.png" width="260" alt="Mobile storefront"> |

## Trading rules, enforced in code

The rules on the [How we trade](screenshots/how-we-trade.png) page are not just copy. Tests fail the build if code breaks them:

- **Card payments only.** No buy now, pay later, because interest (riba) is not allowed.
- **Honest prices.** No compare-at or "was" prices, and no fake sales or countdowns.
- **Halal by proof.** A product is labelled halal only while its certificate is on file and in date.
- **Only what's on the shelf.** Stock is taken atomically at payment. A line that sells out mid-payment is refunded automatically.

## Architecture

```mermaid
flowchart LR
  buyer["Buyer browser"] --> app["Next.js 16 app (server components, server actions)"]
  seller["Seller dashboard"] --> app
  admin["Admin console"] --> app
  app --> auth["withAuth and session check on every route and page"]
  auth --> db[("PostgreSQL")]
  app --> stripe["Stripe Connect"]
  stripe -->|"payment_intent.succeeded webhook (signed)"| app
  app --> blob["Blob storage (photos, certificates)"]
  app --> mail["Email (magic links, order notes)"]
```

**Stack:** Next.js 16 (App Router), React 19, TypeScript, PostgreSQL (PGlite in development and tests), Stripe Connect, Zod, Tailwind v4, Vitest, Playwright, GitHub Actions.

## Money that is never sent twice

One order with three shops means one buyer payment and three seller payouts. Networks time out, users double-click, and servers crash mid-call. Every transfer and refund follows the same state machine:

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> sending: claimed in the database first
  sending --> paid: Stripe confirmed, id stored
  sending --> failed: Stripe refused or did not answer
  failed --> sending: retry with a new attempt number
  sending --> sending: stuck over 5 minutes, re-checked
  paid --> reversed: refunded later
  sending --> reversed: refund landed mid-send
```

1. **Claim before send.** A row is moved to `sending` in one conditional `UPDATE` before Stripe is called, so two callers can never send the same payout.
2. **Ask Stripe first.** Before any retry, Stripe is searched for an earlier attempt, matched on our own transfer id in metadata, and that result is adopted instead of sending again.
3. **Idempotency keys on every call** (`tj-transfer-<row>-<attempt>`). A new attempt number means a refused request is never replayed forever.
4. **Paid is written only with Stripe's id.** If a refund cancelled the payout while it was in flight, the money is taken straight back.

Excerpt from the payout code (trimmed):

```ts
// Claim the row first, so two callers can never send the same transfer at once.
const [claim] = await db.query<{ attempt: number }>(
  `UPDATE transfers SET status = 'sending', claimed_at = now(), error = NULL
    WHERE id = $1 AND (status IN ('pending','failed')
      OR (status = 'sending' AND claimed_at < now() - interval '5 minutes'))
    RETURNING attempt`,
  [row.transfer_id],
);
if (!claim) {
  const [now] = await db.query<{ status: string }>("SELECT status FROM transfers WHERE id = $1", [row.transfer_id]);
  return now?.status ?? "missing";
}
const found = await findSentTransfer(stripe, row.order_id, row.transfer_id, sellerOrderId);
const tr =
  found ??
  (await stripe.transfers.create(
    {
      amount: row.amount_cents,
      currency: CURRENCY,
      destination: row.stripe_account_id,
      transfer_group: row.order_id,
      metadata: { tj_transfer_id: row.transfer_id, seller_order_id: sellerOrderId },
    },
    { idempotencyKey: `tj-transfer-${row.transfer_id}-${claim.attempt}` },
  ));
```

**How it's proved:** tests run against a fake Stripe that stores idempotency keys and can be told to *move the money and then lose the answer*. The tests check that a lost answer is adopted rather than paid again, that a refused key is never replayed, and that a refund racing an in-flight payout ends reversed.

The browser and the webhook can also finish the same payment at the same moment. Row locks (`SELECT … FOR UPDATE`) make exactly one order.

## Security enforced by architecture tests

`tests/architecture/rules.test.ts` reads the source tree and fails CI with a fix-it message if any change:

- adds an API route that is not wrapped in `withAuth`
- reads a request body without Zod validation (malformed JSON is a 400, never a 500)
- imports server code, database clients or secrets into a client file
- has a server action that does not check the role as its first statement
- has a private page that does not check the session itself
- uses `dangerouslySetInnerHTML`, `eval` or `new Function`
- builds SQL from strings or template literals
- offers buy now, pay later, or shows a "was" price
- commits a secret: Stripe, Google, Neon or Resend keys, private keys, `.env` files
- calls the AI model (Gemini) from anywhere outside the one gated Amaanah module

Each rule was proven by planting a violation and watching CI catch it.

## Built with AI, held to a higher bar

Tujjār was built with Claude Code as the engineering team, under a house-rules file (`AGENTS.md`) that every agent reads:

1. A written design spec, then a task-by-task plan.
2. Every task is test-first: a test that fails, then the code that makes it pass.
3. The architecture tests above stop an agent from "fixing" a failure by weakening a rule.
4. A fresh AI reviewer with no prior context read the whole branch and found 5 real issues, including a refund racing an in-flight payout. Each was fixed with a test that failed first.

## Quality gates

- **164 automated tests** (Vitest). Every page is also checked in a real browser with Playwright at phone and desktop widths.
- **CI, two jobs on every push:**
  - *App checks:* typecheck, lint, tests, build.
  - *Database schema:* on a throwaway Postgres, apply `schema.sql`, re-apply every migration twice to prove they are idempotent, check that the migrations alone build an identical database, and seed twice.

## Amaanah

**Amaanah (أمانة, "trust") is a subscription AI assistant for Tujjār sellers**, built on Google Gemini, for $19.99 CAD a month.

- **What it does for a seller:** drafts listings from the seller's notes or a product photo, translates listings into French for Quebec buyers, writes Instagram captions that link to the product, drafts answers to buyers' questions from the product and the shop's terms, and answers "how is my shop doing" from the shop's last 30 days.
- **Planning, with no model involved:** a restock forecast ("sells out in about 9 days at this pace"), a Ramadan and Eid planner that shows what sold before the same season last year (Umm al-Qura dates, marked "expected"), low-stock emails, and a Friday summary email sent by a secret-protected cron, once per shop per week.
- **How it is paid for:** sellers subscribe monthly through Stripe Billing. Card only, no interest and no pay-later. Each shop gets 200 requests a month, claimed atomically, so model cost stays inside the subscription. The planning features and emails are free.
- **What it may do alone:** nothing public. Every draft goes back to the seller, and only the seller's own button publishes an answer or saves a listing. A check rejects drafts that call a product halal without an approved, in-date certificate, or that invent discounts.
- **Accountability:** every request is written to an audit log. Tests check that it reads only its own shop's data and never puts a buyer's name, email or address in a prompt, and a CI rule keeps every model call inside one gated module.

```mermaid
flowchart LR
  s["Seller"] -->|"asks or drafts"| gate{"Subscribed and under the monthly cap?"}
  gate -->|"no"| stop["Friendly message, nothing counted"]
  gate -->|"yes"| a["Amaanah"]
  a --> g["Gemini"]
  a -->|"draft"| check{"Honest? No unbacked halal claim, no fake discount"}
  check -->|"yes"| s
  s -->|"presses Publish or Save"| act["Permission-checked server action"]
  a --> log[("Audit log")]
  act --> log
```

## Author

**Abdullahi Salami** · [LinkedIn](https://www.linkedin.com/in/abdullahi-salami-4a8788218) · [Portfolio](https://abdullahi-portfolio-hhpp.vercel.app) · [GitHub](https://github.com/Hero-Sphinx)
