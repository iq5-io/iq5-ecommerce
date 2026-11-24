# Product accuracy review — index-v2.html

This review checks the site's copy and pictures against what the product does today. Line numbers refer to
`index-v2.html` at the time of the review.

`index-v2.html` keeps the copy of `index.html` (three pillars: Pricing, Profit, Daily brief). It changes the hero tag,
the step icons and the freshness section, which is now a timeline. The pricing promises, the €0.65 share and the
settlement timing are correct. The findings below are what still needs to change.

## Fix

### 1. The profit figure doesn't include product costs (lines 417, 476, 483)

The figure is the same in two places:

- the hero's "What you kept · October €31,290";
- the Profit card's "Fees, ads, refunds, costs −€16,910 · You keep €31,290".

It is the store's **Money flow** net, built from Amazon's settlement: fees, ads, refunds and storage, with
reimbursements added. **Product costs are not in it**, because Amazon doesn't know them.

Yet the card says "Real profit after Amazon fees, ads, refunds **and your product costs**". The product has no
single figure that holds both:

| Figure | Product costs | Store costs (storage, subscription, inbound fees) |
|---|---|---|
| Profit, per product | in | out |
| Money flow, the store | out | in |

**Suggestion, either:**

- keep the store net and say "after Amazon fees, ads and refunds", with the line labelled "Fees, ads, refunds and
  store costs";
- or show per-product profit with a "Product cost" line.

### 2. "Next morning · Sales, visits and ads from yesterday" (line 537)

This claim is stronger than in `index.html` ("Next day"). Sales from orders arrive the next day. Amazon's Sales &
Traffic report (visits, buying rate) and its Ads reports often land 1–2 days late. The product itself says so on
Today: "From your data to Nov 15 · today still arriving".

**Suggestion:** "Next day: sales. 1–2 days: visits and ads." Or keep a single item, "Within 1–2 days".

### 3. "Traceable to every order" (line 478)

The store net includes costs that belong to no order (storage, subscription). Money flow traces each figure to its
settlement lines; Profit traces to the orders.

**Suggestion:** "traceable to every payout line", or "every order and payout".

### 4. "Why?" on "Buy Box lost" (line 492)

The product's "why" sheets (Explain) cover sales down, losing money, margin shrinking and ads not paying back. A lost
Buy Box opens the product on Pricing performance instead: who holds it, at what price, and what the repricer did.

**Suggestion:** "See prices" on that row.

### 5. "Nothing is estimated" (line 554)

This is true, but a product without a product cost counts it as zero, so its profit reads high. The product flags
this; the page doesn't say it.

**Suggestion:** add "A product without a cost is flagged, so you know its profit reads high."

## Small (design)

### 6. The timeline's scale (lines 530–533)

The ticks are uneven: 1 day sits at 25%, 1 week at 60% and 2 weeks at 100%. The axis looks linear but isn't, so
"Final profit" seems to arrive sooner than it does.

**Suggestion:** space the ticks evenly and label the axis as a sequence ("Minutes · Next day · 1–2 weeks"), or draw
it to scale.

### 7. A second accent colour (lines 58–59, 93–94)

Violet marks "Sales" in the timeline. `design-language.md` says "one accent", with colours only as signals inside
product views. Indigo and sky are already in use.

**Suggestion:** use a neutral (slate) for the sales pin.

## Done well

- **"FBA and FBM" in the hero tag** (line 400). The repricer handles both, including the price gap between an FBA and
  an FBM offer. This closes an earlier gap.
- **The timeline.** It answers "how fresh are the numbers?" at a glance, and its aria-label is complete.
- **The step icons.** They make the three steps scan faster without adding copy.

## To confirm before launch

- **"Within minutes" for prices.** This holds while Amazon's offer-change notifications arrive promptly and the
  per-ASIN cooldown (`workers.anyOfferChanged.cooldownMs`) stays short. Confirm on production.
- **The brand.** The page still says IQ5. Swap the name, logo, title and footer once the product brand is chosen; IQ5
  B.V. stays as the legal line.

## Owner's choice

- **Advertising and Store health** ("why sales changed") appear only in the FAQ. One line under the pillars would
  keep them visible, for example: "Also: ads against all sales, and why sales changed."
- **Team access and several stores or marketplaces** fit as FAQ lines.
- **`website-brief-v3.md`** still describes five areas. Align it with the three pillars, or note that the page
  follows `design-language.md`.
