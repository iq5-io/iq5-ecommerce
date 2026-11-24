# IQ5 — One-Page Marketing Website Brief

**Purpose:** A complete product, messaging, content, design, and implementation brief for the coding agent building IQ5's public one-page website.

**Status:** Working brief for implementation. Product capabilities are based on the current IQ5 Product Overview supplied by the founder; positioning and website recommendations are based on the founder's direction. **Do not treat sample UI data, unconfirmed pricing, or future features as live product claims.**

---

## 1. What we are building

Build a **single-page, modern, trustworthy, conversion-oriented marketing website** for IQ5, a software product for Amazon sellers. This is a **public marketing landing page**, not a redesign of the logged-in customer portal and not a generic AI startup website.

A visitor should understand within **10 seconds**:

1. IQ5 is for people selling on Amazon.
2. It automatically manages competitive pricing within their limits.
3. It shows what they *actually earn*, not merely their sales.
4. It explains what is going well, what is going wrong, and what deserves attention today.
5. They can take a clear next step to try, see, or contact IQ5.

**Primary objective:** Generate qualified interest and sign-ups from small and medium-sized Amazon sellers, especially owner-operated businesses and resellers. **Secondary objective:** Explain the product without overwhelming visitors with features or technical jargon.

## 2. Brand philosophy — non-negotiable

### We don't sell technology. We sell clarity.

Amazon sellers have products to source, stock to manage, orders to ship, advertising bills to pay, and a business to run. Many do not have a pricing specialist, data analyst, or operations team. They should not need one to understand their business.

**We are not:**

- Another vague “AI-powered, super-intelligent eCommerce platform.”
- An everything-for-everyone marketplace suite.
- A wall of 50 charts that leaves the owner to work out what matters.
- A vendor promising “skyrocket your sales,” “guaranteed Buy Box wins,” or magical automation.
- A product that treats higher revenue as proof of higher profit.
- A service requiring the customer to understand algorithms, machine learning, or technical integrations before seeing the value.

**We are:**

- A practical daily companion for an Amazon seller.
- A tool that helps sellers **price competitively without blindly sacrificing margin**.
- A clear view of **real product profit and overall store money flow**.
- A platform that explains **what changed, why it matters, and what to look at next**.
- A way for small teams to operate with more confidence and less spreadsheet work.

**Core principle:** *Know what's happening. Understand why. Know what to do next.*

**Important nuance:** IQ5 may use sophisticated engineering, data processing, rules, and analytics under the hood. We do not hide this, but it is not the headline. Talk about customer outcomes first; explain the technology only when needed to establish trust.

## 3. Who we are speaking to

### Primary audience

Small and medium-sized **Amazon third-party sellers**, particularly resellers/distributors who compete with other sellers on the same listings and need to manage the Buy Box, prices, fees, advertising, and margins. Often the owner is also the operations manager. Their catalog may range from tens to thousands of SKUs. They may use FBA, FBM, or both.

### Other relevant audiences

- Amazon brand/private-label sellers who want profit visibility and advertising health, even when repricing competition is less central.
- Pricing or marketplace operators who need reliable price controls and explanations.
- Agencies and technology platforms that may integrate via APIs. This is a **secondary** audience; do not let enterprise API messaging dominate the page.

### Geography

Focus on European sellers, especially Netherlands and Germany, while keeping the English-language page internationally understandable. The current product document describes Amazon marketplace connections across EU, North America, and Far East regions. Do not imply that only Netherlands-based sellers can use the product.

### Voice of the customer

Write for a real seller, not a software buyer evaluating AI infrastructure:

- “Am I actually making money?”
- “Which products are costing me money?”
- “Why did sales drop?”
- “Am I losing the Buy Box?”
- “Should I lower my price or stop chasing this competitor?”
- “Are my ads worth what I spend?”
- “Where is this month heading?”
- “What should I check this morning?”

## 4. Product truth — capabilities available today

Use the following as the **source of truth for the marketing site**. Translate into customer language; avoid exposing all implementation details in the main copy.

### A. Automatic repricing (the core)

- Reacts to Amazon offer-change notifications in near real time.
- Uses **34 explicit pricing rules** covering competitive offers, no Buy Box, and single-offer scenarios.
- Can **raise, lower, or hold** prices, not just race downward.
- Seller sets **minimum and maximum prices** per SKU; changes stay within these limits.
- Enable or disable pricing per product and FBA/FBM channel; edit individually or in bulk.
- Pricing performance shows Buy Box status over time, price changes, Amazon responses, and understandable explanations.

**Customer translation:** “Stay competitive without losing control of your prices.”

**Avoid:** “Guaranteed Buy Box,” “always the highest winning price,” “fully AI-optimized pricing,” or guaranteed margin protection independent of the seller's chosen floor and cost inputs.

### B. Real product profit

- SKU-level sales, net profit, margin, and advertising spend over time.
- Uses **actual recorded costs**: Amazon fees, refunds, ad spend, and seller-entered product cost (COGS).
- Does **not** invent or allocate missing costs as if they were exact.
- Figures are traceable to the underlying orders and payouts.
- A waterfall explains where the revenue went.

**Customer translation:** “Know what you keep, not just what you sell.”

**Qualification:** Product profit depends on the completeness of Amazon data and on the seller entering accurate COGS. Do not imply IQ5 knows costs the customer has not supplied.

### C. Store-level money flow

- A separate store-level P&L / money flow view, based on Amazon settlement entries.
- Includes costs that cannot be assigned to an individual SKU, such as storage, subscription, inbound placement, and deal fees.
- Transaction ledger supports inspection of underlying records.
- Distinguish **product profitability** from **overall store money flow**; they answer different questions.

**Customer translation:** “See where the money really goes.”

### D. Sales and traffic diagnosis

- Helps explain whether a sales change is associated with traffic, conversion, or Buy Box performance, including product-level context.

**Customer translation:** “Sales dropped? See what changed before you react.”

**Avoid:** Claiming perfect causal diagnosis in every situation.

### E. Advertising health

- Tracks ad spend, attributed sales, ACOS, ROAS, and especially **TACoS** (ad spend compared with total sales).
- Compares campaign performance across 7-, 14-, 21-, and 28-day windows.
- Explains deterioration through engagement, conversion, or efficiency signals.
- This is a **budget-owner health check**, **not** a keyword bidding manager.

**Customer translation:** “Know whether your advertising is helping your business.”

**Avoid:** Saying IQ5 automatically changes Amazon Ads bids, pauses campaigns, or manages advertising budgets. Those capabilities are **not established** in the current product overview.

### F. Today — the daily starting point

- An everyday overview designed to be understood in approximately two minutes.
- Summarizes yesterday, shows where the month may be heading with a forecast, and surfaces items needing attention: money-losing products, shrinking margin, Buy Box losses, slipping ad performance.
- Provides context and supporting figures; inbox and notification bell repeat the attention list.
- Custom dashboards also exist, but **Today** should be the centerpiece of the website story.

**Customer translation:** “Open IQ5. Know what matters today.”

**Avoid:** Implying the system independently executes every suggested business action.

### G. Integrations and account model

- Official Amazon OAuth connections via **Selling Partner API** and **Amazon Ads API**.
- Approvals obtained in November 2025; **IQ5 eCommerce** app is listed in the Amazon Appstore, according to the product document.
- Synchronizes orders, settlements, inventory, listings, sales and traffic, and advertising reports subject to Amazon's API limits.
- Supports multiple stores / ads profiles, team members, and per-store access controls.

**Trust message:** “Connect your Amazon store securely through Amazon's official authorization flow.”

**Do not** display fabricated badges, certifications, security guarantees, customer logos, ratings, or review counts.

## 5. Positioning and differentiators

**Category:** Amazon repricing + profit analytics + daily operational insights.

**Primary differentiator:** These are not disconnected tools. Pricing decisions, real product profit, Amazon settlement data, advertising health, and daily explanations live in one coherent product.

**Second differentiator:** The product does not stop at charts; it helps a non-specialist understand **what happened and what to review next**.

**Third differentiator:** Pricing behavior and financial figures can be inspected and explained, rather than accepted as black boxes.

**Tone toward competitors:** Do not attack or name competitors in the hero. Differentiate by being clearer and more grounded. A tasteful contrast such as **“No buzzwords. Just answers.”** is appropriate. Avoid unverifiable superiority claims.

## 6. Messaging hierarchy

### Recommended hero (use as primary default)

**Eyebrow:** `IQ5 · FOR AMAZON SELLERS`

**H1:** `Know your numbers. Know your next move.`

**Supporting line:** `Automatic repricing, real profit tracking, and clear daily insights. See what's working, what's not, and what needs your attention.`

**Primary CTA:** `Get started` (only if a real signup flow exists; otherwise `Request access` or `Book a demo`, connected to a real destination)

**Secondary CTA:** `See how IQ5 works` (scroll to product walkthrough)

**Short trust line:** `Built for Amazon sellers · Official Amazon connection · Your prices stay within your limits`

### Alternative hero to consider (do not display multiple hero variants at once)

**H1:** `Sell smarter on Amazon. Keep more of what you earn.`

**Subheading:** `IQ5 keeps your pricing competitive, shows your real profit, and helps you decide what needs attention every day.`

### Brand manifesto / contrast section

**Headline:** `We don't sell technology. We sell clarity.`

**Body:**

> You have products to sell, orders to ship, and a business to run. You shouldn't need to understand AI or spend your evenings in spreadsheets to know how your store is doing. IQ5 shows you what's working, what's costing you money, and what deserves your attention.

**Short punchline:** `No buzzwords. Just answers.`

**Product promise:** `Know what's happening. Understand why. Know what to do next.`

Use the manifesto as a **short section**, not a lengthy anti-AI rant. The page must still clearly sell the actual product.

## 7. Proposed one-page structure and copy

Aim for a polished page that can be skimmed in under two minutes. Each section should have one job. Use real product screenshots if available; otherwise create clearly labeled **illustrative UI mockups** consistent with the product, never present mock data as customer evidence.

### Section 1 — Navigation

- IQ5 wordmark / logo (use real assets if present).
- Anchors: `How it works`, `Features`, `Pricing`, `FAQ` (only include pricing if real plans are supplied).
- Primary CTA at the right: `Get started` / `Request access` / `Book a demo` according to actual flow.
- On mobile, simple accessible navigation; avoid a complex mega-menu.

### Section 2 — Hero

- H1 and supporting copy from §6.
- Primary and secondary CTA.
- **Hero visual: Today dashboard** with a clear daily summary and a few meaningful signals, not a generic stock photo or glowing AI brain.
- Example illustrative UI: “Yesterday's sales,” “Net profit,” “Buy Box status,” and an attention card: “3 products need a look.” Mark all sample figures as illustrative.
- Visual emphasis: a **human-readable explanation** should stand out more than a chart.

### Section 3 — The real seller problem

**Headline:** `Running your store shouldn't mean guessing.`

Use 3 short problem statements:

1. `Sales look good. But are you making money?`
2. `A competitor drops their price. Should you follow?`
3. `Sales slow down. What actually changed?`

Transition: `IQ5 connects the numbers and gives you a clearer answer.`

### Section 4 — Three product pillars

**Headline:** `Three things you need. Working together.`

**Card 1 — Smart repricing**

`Stay competitive without racing to the bottom.`

`IQ5 adjusts Amazon prices as offers change, always within the minimum and maximum you set. See what changed and why.`

**Card 2 — Real profit**

`Know what you keep, not just what you sell.`

`See profit per product, Amazon fees, refunds, ad spend, and your product costs. Follow the numbers back to real transactions.`

**Card 3 — Daily answers**

`Know what needs attention today.`

`See where your month is heading, why performance changed, and which products or campaigns deserve a closer look.`

### Section 5 — Product story / explainable insights

**Headline:** `Not just another dashboard.`

**Supporting line:** `A useful number tells you what happened. A useful explanation helps you decide what to do.`

Show 3–4 **example insight cards**. These are **illustrative website examples**, not promises that every exact sentence exists as a generated alert today:

- **Buy Box / pricing:** `Your product lost the Buy Box. Matching the current competitor would go below your minimum price. Review this product instead of cutting blindly.`
- **Profit:** `This product has strong sales but low profit after Amazon fees, refunds, and advertising. Check whether it is worth continuing.`
- **Advertising:** `This campaign's efficiency has declined over recent weeks. Review the budget and product profitability before spending more.`
- **Forecast:** `At the current pace, this month's sales are trending below last month. Check the products driving the difference.`

**Critical guardrail:** “Review,” “consider,” “check” are appropriate. Do not say IQ5 automatically pauses products, switches off campaigns, stops restocking, or changes ad budgets. It currently provides analysis and insight, while repricing is the established automated action.

### Section 6 — How it works

**Headline:** `Connect your store. Get a clearer picture.`

Three simple steps:

1. **Connect Amazon.** `Authorize your store through Amazon's official connection.`
2. **Set your price limits.** `Choose which products to reprice and the limits you are comfortable with. Add your product costs for meaningful profit reporting.`
3. **Check in each day.** `IQ5 tracks prices, sales, fees, and advertising so you can see what changed and where to focus.`

**Important:** Sync timing depends on Amazon data/report availability. Do not promise every analytics metric updates in real time.

### Section 7 — Real numbers, not guesses

**Headline:** `See the numbers behind the numbers.`

**Copy:** `Sales aren't profit. IQ5 brings together Amazon fees, refunds, ad spend, and the product costs you provide. Explore product profit, store-level money flow, and the transactions behind each figure.`

Suggested visual: revenue-to-profit waterfall next to a short transaction drill-down. Distinguish **SKU profit** from **store P&L** and do not imply all store-level costs are allocated to each SKU.

### Section 8 — Who it's for

**Headline:** `Built for people who actually run Amazon stores.`

- `Independent sellers and resellers`: Keep pricing competitive across shared listings.
- `Owners and small teams`: Understand profit and daily priorities without hiring an analyst.
- `Growing Amazon businesses`: See product performance, ad health, and store money flow in one place.

Keep this section short; it can be merged into another section if page length is too long.

### Section 9 — Pricing (conditional)

**Headline:** `Simple plans. Grow at your own pace.`

Business intent: affordable, volume-oriented subscriptions with package tiers, likely varying by store count and SKU/product limits. **Exact prices, package names, included features, trials, and billing terms are NOT confirmed.**

**Implementation requirement:**

- If the repository contains **approved live pricing**, use it exactly and provide clear plan limits.
- Otherwise, **do not invent €19/€49/€99 prices or fabricate plans**. Render a simple teaser: `Plans for sellers of different sizes. Pricing details coming soon.` with a working `Request pricing` or `Talk to us` CTA, or omit the section pending confirmation.
- No “free trial,” “cancel anytime,” “no credit card required,” or money-back claims unless verified.

### Section 10 — FAQ

Keep to 4–6 concise questions. Suggested content:

**Does IQ5 sell products on Amazon for me?**  
`No. IQ5 is software for sellers who already run an Amazon business.`

**Will IQ5 lower my prices below my minimum?**  
`No. Automated repricing follows the minimum and maximum prices you configure.`

**Can IQ5 tell me my real profit?**  
`IQ5 uses recorded Amazon fees, refunds, ad spend, and the product costs you enter. You can inspect the underlying transactions.`

**Does IQ5 manage my Amazon ads automatically?**  
`IQ5 helps you understand advertising performance and spot changes. It is not an automated keyword-bidding tool.`

**Do I need a technical team?**  
`IQ5 is designed to help business owners and small teams understand their store without needing to be data experts.`

**How do I connect my Amazon store?**  
`Through Amazon's official authorization flow.`

### Section 11 — Final CTA

**Headline:** `Spend less time figuring out the numbers. More time running your business.`

**Body:** `Keep your pricing competitive, understand your profit, and know what matters next.`

**CTA:** Use the same verified primary action as the hero.

### Section 12 — Footer

- IQ5 branding.
- Short product description: `Repricing, profit analytics, and daily insights for Amazon sellers.`
- Real contact address / contact route only if present in the repo.
- Privacy Policy and Terms only if real pages exist; if absent, flag as launch blockers rather than create fictitious legal content.
- Appropriate copyright year dynamically or from the current project convention.
- Avoid an Eva Commerce logo, relationship claim, endorsement, or partner badge.

## 8. Design direction

**Personality:** Clear, capable, modern, grounded, calm, practical. Professional SaaS quality without enterprise jargon or excessive visual noise.

**Desired impression:** “This product understands the work I do every day.”

**Visual principles:**

- Favor spacious typography, strong contrast, clean grids, and restrained accents.
- Show real product context: a daily summary, a pricing decision, a profit breakdown, a meaningful alert.
- Prefer authentic product screenshots where available. If the agent can inspect the current portal UI, reuse its actual visual language and terminology.
- Build a clear reading rhythm: hero → seller problem → three pillars → examples → how it works → proof → CTA.
- Use subtle motion only where it clarifies interaction. Honor reduced-motion preferences.
- Avoid generic AI graphics, robots, neural networks, sci-fi gradients, fake glowing data streams, warehouse stock photography, and crowded feature mosaics.
- Do not make a homepage that looks like a financial trading terminal.
- Use realistic, understandable examples, but label demo numbers clearly and do not imply customer results.

**Product screenshots:** If the current portal exists in the codebase, inspect the actual `Today`, `Pricing`, `Profit`, `Money flow`, and `Advertising` screens before producing website visuals. The hero should feature the Today experience because it conveys the daily value proposition best.

## 9. Writing and UX rules

### Use

- `Know your numbers.`
- `Know your next move.`
- `Stay competitive without losing control.`
- `Real profit, not just sales.`
- `See what changed and why.`
- `What needs your attention today?`
- `No buzzwords. Just answers.`
- `We don't sell technology. We sell clarity.`

### Avoid

- `Revolutionary AI-powered intelligent commerce ecosystem`
- `Supercharge your sales with next-generation algorithms`
- `Unlock unparalleled insights and hypergrowth`
- `Guaranteed Buy Box dominance`
- `Maximize profits automatically` (not an established guarantee)
- `Fully automated store management`
- `Autonomous ad campaign optimization`
- Unexplained acronyms in headlines (ACOS, TACoS, SP-API, COGS). Explain them in supporting content where relevant.

**Language:** English, short sentences, everyday vocabulary. Direct but not condescending. Speak to a seller as a competent business owner. Avoid marketing hype and unnecessary exclamation marks.

**CTA wording:** Choose one consistent primary action across hero, navigation, and footer. Every CTA must work; never create dead buttons.

## 10. Product maturity and accuracy guardrails

The current product overview distinguishes **built today** from **future candidates**. Respect that boundary.

### Do not market these as shipped without verifying implementation

- Inventory/restock risk insights.
- FBA reimbursement recovery.
- Unified cross-store view (multi-store accounts exist; a consolidated cross-store dashboard is listed as future work).
- Product names/images across every UI view.
- Repricing decisions that already incorporate inventory, sales velocity, and ads in the proposed future manner.
- Advanced Buy Box slipping / price-response insights listed for MVP 3.
- Google or Facebook data integrations.
- MFA or SSO.
- Automated advertising bid/budget management.
- Automatic product delisting, product pausing, or business decisions without user review.

### Avoid unsupported claims

- Invented customer counts, savings percentages, revenue lifts, or case studies.
- “Best,” “#1,” “most accurate,” or guaranteed outcomes.
- Fabricated testimonials or logos.
- Promises that Amazon reports and all financial data are instantaneously available.
- Claims that IQ5 calculates unknown product costs or allocates expenses it explicitly does not allocate.

### Company/partner correction

The older business plan and parts of the current Product Overview mention **Eva Commerce** as a customer/partner and distribution channel. **The founder explicitly states IQ5 has no current relationship with Eva Commerce.** Treat those references as historical/outdated. The website must present IQ5 as an **independent product** and must **not** imply an active partnership, integration endorsement, access to Eva data, or Eva customer base.

The supplied Product Overview identifies the company as **IQ5 B.V., Utrecht, Netherlands, founded July 2025**. Use company/legal details only after checking current site/legal copy; do not reframe the business as pre-incorporation merely because the older business plan was written before incorporation.

## 11. Technical implementation guidance for the coding agent

This is a **content/design brief**, not a mandate to change the product's application architecture.

1. **Inspect the existing repository first:** framework, routes, design system, components, fonts, logo, current marketing site, screenshots, legal pages, analytics setup, and CTA destinations.
2. **Reuse existing stack and conventions.** Avoid unnecessary dependencies, rewrites, or an unrelated new app.
3. **Implement one public responsive landing page** with semantic sections and accessible navigation.
4. **Mobile-first:** ensure readable typography, correct wrapping, tappable CTAs, and graceful stacking of product visuals.
5. **Accessibility:** semantic HTML, keyboard navigation, visible focus, contrast, accessible labels, alt text, reduced-motion support.
6. **Performance:** optimize images, lazy-load below-the-fold media, avoid heavy animations and unnecessary client-side JavaScript.
7. **SEO:** descriptive title and meta description, one H1, logical H2/H3 hierarchy, canonical URL only if known, Open Graph metadata using real assets.
8. **Copy:** implement the customer-first wording above, adapting for natural flow without adding unsupported features or claims.
9. **CTA wiring:** use real existing signup/demo/contact flows. If destinations are unknown, mark them as required decisions; do not invent links or pretend forms submit.
10. **Pricing:** do not hardcode guessed prices or plan entitlements.
11. **Screenshots/data:** real product screenshots preferred; illustrative data must be explicitly identified as examples.
12. **Do not touch logged-in application behavior**, pricing engine logic, API credentials, or production infrastructure for this marketing task.
13. **Verification:** run existing build/lint/test commands when available, check mobile/desktop layouts, test navigation and CTA links, and report any unresolved launch blockers.

### Suggested SEO content (adjust to actual domain and final copy)

**Title:** `IQ5 — Amazon Repricing, Real Profit & Daily Insights`

**Meta description:** `Stay competitive on Amazon with automatic repricing, real product profit tracking, and clear daily insights. Know what's working and what to do next.`

## 12. Decisions to resolve before publishing

These should not block creation of the layout and copy, but must be verified before launch:

- What is the **primary CTA** and its real destination: sign up, request access, demo, or contact?
- What are the **approved subscription prices**, package names, SKU limits, store limits, billing terms, and trial policy?
- Which **real product screenshots** and brand assets can be used?
- What are the **contact**, privacy, and terms URLs?
- Which supported languages/locales are planned for the public site?
- Are there verified testimonials or performance results? If not, omit social proof rather than fabricate it.

## 13. Acceptance criteria

The page is ready for review when:

- [ ] A first-time visitor immediately understands **IQ5 is for Amazon sellers**.
- [ ] The hero communicates **repricing + real profit + daily insights** without AI buzzwords.
- [ ] The brand contrast is present: **“We don't sell technology. We sell clarity.”**
- [ ] The page clearly demonstrates **what happened / why / what next** through product-relevant examples.
- [ ] Repricing controls and seller-set price limits are explained accurately.
- [ ] Product profit and store money flow are not conflated.
- [ ] Advertising is positioned as **analytics/diagnosis**, not automated campaign management.
- [ ] No future feature is presented as already available.
- [ ] No active Eva Commerce relationship is suggested.
- [ ] No invented prices, testimonials, results, or certifications appear.
- [ ] All CTAs are real and functional or explicitly flagged as pending.
- [ ] The page is polished and usable on mobile and desktop.
- [ ] Accessibility, performance, and SEO basics are addressed.

---

## Final instruction to the coding agent

**Do not build a website that sells the sophistication of the technology. Build a website that sells relief from everyday uncertainty.**

The visitor is not asking how advanced the algorithm is. They want to know whether they are making money, why a product is struggling, whether competing on price makes sense, whether advertising is working, and what they should pay attention to today.

**IQ5 should feel like the place an Amazon seller opens every morning to understand the business — not another tool that creates more work.**
