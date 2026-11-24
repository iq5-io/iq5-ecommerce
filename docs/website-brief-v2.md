# IQ5 — One-Page Marketing Website Brief

**Purpose:** A complete product, messaging, content, design, and implementation brief for the coding agent building IQ5's public one-page website.

**Status:** Final consolidated messaging pass (22 November 2026), aligned with the initial `index copy.html` implementation. Working brief for implementation. Product capabilities are based on the current IQ5 Product Overview supplied by the founder; positioning and website recommendations are based on the founder's direction. **Do not treat sample UI data, unconfirmed pricing, or future features as live product claims.**

---

## 1. What we are building

Build a **single-page, modern, trustworthy, conversion-oriented marketing website** for IQ5, a software product for Amazon sellers. This is a **public marketing landing page**, not a redesign of the logged-in customer portal and not a generic AI startup website.

A visitor should understand within **10 seconds**:

1. IQ5 is for people selling on Amazon.
2. It automatically adjusts prices within their limits to help them compete for profitable sales—not just the lowest price.
3. It shows what they *actually earn* from individual products and across their store, not merely their sales.
4. It explains what is going well, what is going wrong, and what deserves attention today.
5. They can take a clear next step to try, see, or contact IQ5.

**Business outcome:** Help sellers make better decisions that can improve **total profit over time**, not merely revenue, Buy Box share, sales volume, or margin per item. IQ5 does **not** currently guarantee or autonomously compute the globally optimal profit-maximizing price across a store.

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
- A tool that helps sellers **compete for profitable sales**, sometimes by lowering prices, sometimes by raising or holding them.
- A way to see **profit per product, profit over time, and the overall store financial picture**. 
- A clear view of **real product profit and overall store money flow**.
- A platform that explains **what changed, why it matters, and what to look at next**.
- A way for small teams to operate with more confidence and less spreadsheet work.

**Core principle:** *Know what's happening. Understand why. Know what to do next.*

**Profit is the goal; price is one of the levers.** A high margin on a handful of orders can produce less total profit than a smaller margin across many orders. More sales are not automatically better either: the extra volume must earn enough after relevant costs. The site should explain this in plain business language without implying IQ5 already performs automated store-wide profit optimization.

**Product scope:** The five current business areas are **Pricing, Product Profit, Advertising Health, Money Flow, and Store Health (Sales & Traffic)**. **Today** is the daily experience connecting them. Inventory data may be synchronized, but **inventory planning, stock forecasting, and restock recommendations are not current website selling points**.

**Audience respect:** These sellers are experienced in business, even if they are not interested in software or technical terminology. Never describe them as uneducated, unsophisticated, or unable to understand. Speak in the vocabulary they use every day: selling price, competitors, Buy Box, orders, fees, advertising spend, margin, profit, and stock. Treat them as capable business owners with limited time, not as beginners who need a lecture.

**The daily assistant promise:** IQ5 is a *daily business assistant* in the practical sense: it brings together the numbers, highlights what deserves attention, and explains the reasons. It does **not** imply a conversational AI chatbot, an autonomous agent, or someone who operates the store on the seller's behalf. Repricing is automated; most other actions remain the seller's decision.

**Business first, philosophy second:** Lead with what the product does and the business outcomes. Place the manifesto after the initial problem section or near the feature story, never as the primary hero message. The visitor should understand the product before encountering our critique of technology buzzwords.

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
- “Will selling more at a lower price actually earn me more?”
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

**Customer translation:** “Better prices. Better business.” or “Compete on price without losing sight of profit.”

**Key commercial nuance:** Do **not** describe IQ5 as a lowest-price follower or a tool whose sole goal is Buy Box wins. The engine can raise, lower, or hold prices, reacting quickly to changing offers while respecting the seller’s limits. The commercial purpose is to support profitable selling over time, balancing the possibility of more units sold against margin per unit. This is the business rationale for repricing, **not** a claim that the current engine models demand curves, optimizes daily store profit, manipulates competitor prices, or guarantees any outcome.

**Avoid:** “Guaranteed Buy Box,” “always the highest winning price,” “fully AI-optimized pricing,” or guaranteed margin protection independent of the seller's chosen floor and cost inputs.

### B. Real product profit

- SKU-level sales, net profit, margin, and advertising spend over time.
- Uses **actual recorded costs**: Amazon fees, refunds, ad spend, and seller-entered product cost (COGS).
- Does **not** invent or allocate missing costs as if they were exact.
- Figures are traceable to the underlying orders and payouts.
- A waterfall explains where the revenue went.

**Customer translation:** “Know what each product earns—not just how many you sell.”

**Explain the difference:** Profit per unit, units sold, and **total product profit over a day or period** are not interchangeable. A product with a lower margin per sale can sometimes earn more in total if it sells more units. Show this as a simple *illustrative* business example, not as a claim that IQ5 automatically predicts demand at alternative prices.

**Qualification:** Product profit depends on the completeness of Amazon data and on the seller entering accurate COGS. Do not imply IQ5 knows costs the customer has not supplied.

### C. Store-level money flow

- A separate store-level P&L / money flow view, based on Amazon settlement entries.
- Includes costs that cannot be assigned to an individual SKU, such as storage, subscription, inbound placement, and deal fees.
- Transaction ledger supports inspection of underlying records.
- Distinguish **product profitability** from **overall store money flow**; they answer different questions.

**Customer translation:** “Know what your whole store earns and where the money goes.”

**Distinction:** Product Profit is the SKU-level view; Money Flow is the store-level view including settlement costs that do not belong to a single SKU. Do not present store-level money flow as a fully reconciled accounting net income or claim IQ5 automatically attributes every overhead cost to products.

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

**Category:** Amazon pricing, profit, advertising and store-performance visibility, with a practical daily business overview.

**Business framing:** The aim is **better total business profit**, not “win the Buy Box at any cost,” “always increase the price,” or “maximize margin per unit.” Automatic pricing is one lever. Profit reporting, store money flow, advertising health, and sales/traffic diagnosis give the owner the wider context for decisions.

**Five customer-facing areas:** Pricing · Product Profit · Advertising · Money Flow · Store Health (Sales & Traffic). **Today** brings them together. Do not let the three-card summary hide Advertising, Money Flow, or Store Health entirely.

**Primary differentiator:** These are not disconnected tools. Pricing decisions, real product profit, Amazon settlement data, advertising health, and daily explanations live in one coherent product.

**Second differentiator:** The product does not stop at charts; it helps a non-specialist understand **what happened and what to review next**.

**Third differentiator:** Pricing behavior and financial figures can be inspected and explained, rather than accepted as black boxes.

**Tone toward competitors:** Do not attack or name competitors in the hero. Differentiate by being clearer and more grounded. A tasteful contrast such as **“No buzzwords. Just answers.”** is appropriate. Avoid unverifiable superiority claims.

## 6. Messaging hierarchy

### Recommended hero (use as primary default)

**Eyebrow:** `IQ5 · FOR AMAZON SELLERS`

**H1:** `Know your numbers. Know your next move.`

**Supporting line:** `IQ5 helps you manage your Amazon prices, see what you really earn, and understand your sales, advertising and costs. Know what needs your attention every day.`

**Note:** Keep the H1. The supporting copy must say what the product does, not just offer a slogan. It should not suggest IQ5 automatically maximizes store-wide profit.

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

**Recommended more practical version for the actual site:**

**Headline:** `You run your business. IQ5 helps you stay on top of it.`

**Body:** `You know how to sell. You shouldn't need to study reports to find out whether you're making money. IQ5 helps manage your prices, shows profit by product and across your store, and helps you see how sales and ads are doing. Open it each day to see what needs a look. The technology stays in the background. You get clear answers.`

**Supporting brand line (small, not dominant):** `We don't sell technology. We sell clarity.`

Prefer this practical version if the existing manifesto feels abstract or like an anti-AI campaign. Do not overuse the word “AI”: even a negative AI message can accidentally make the page about AI rather than the seller's business.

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

**Headline:** `Better prices. Clearer profit. Smarter daily decisions.`

This more literal heading is preferred over `Three things you need. Working together.` because it tells the seller what the product does immediately.

**Card 1 — Pricing**

`Better prices. Better business.`

`The lowest price is not always the best price. IQ5 raises, lowers or holds your Amazon prices as offers change, always within the limits you set. Stay competitive without chasing every price cut.`

**Card 2 — Product profit**

`Know what each product really earns.`

`See profit by product and over time, after recorded Amazon fees, refunds, advertising and the product costs you enter. A higher margin on one sale does not always mean more total profit.`

**Card 3 — Your daily overview**

`Know what needs attention today.`

`See how sales, profit and advertising are doing, where the month is heading, and what deserves a closer look.`

**Immediately below or beside these three cards, make the full product scope unmistakable:**

- **Advertising:** `See whether your ad spend is paying off.` (analysis only; no automatic ad management)
- **Money Flow:** `See what your whole store earns and where the money goes.`
- **Store Health:** `See whether traffic, conversion or Buy Box changes are affecting sales.`

These are **current capabilities**, not future add-ons. They deserve visible copy and clear visual examples even if the design retains a three-pillar layout.

### Section 5 — Product story / explainable insights

**Headline:** `Know what happened. Know what to do next.`

Prefer this customer-outcome headline over the more generic `Not just another dashboard.`. The latter may remain as small supporting text.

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

**Headline:** `More sales don't always mean more profit.`

**Plain-language explanation:** `Selling 10 items with €5 profit each earns €50. Selling 40 items with €2 profit each earns €80. The right price is the one that helps your business earn more overall—not necessarily the highest price or the lowest.`

This is an **illustrative comparison**, not a claim that IQ5 predicts how many units a seller will sell at each price or autonomously chooses a store-wide profit maximum.

**Secondary headline:** `See the numbers behind the numbers.`

**Copy:** `Sales aren't profit. IQ5 brings together recorded Amazon fees, refunds, ad spend, and the product costs you provide. See what each product earns, what your store earns from Amazon settlements, and the transactions behind the numbers.`

Suggested visual: revenue-to-profit waterfall next to a short transaction drill-down. Distinguish **SKU profit** from **store P&L** and do not imply all store-level costs are allocated to each SKU.

### Section 8 — Who it's for

**Headline:** `Built for people who actually run Amazon stores.`

- `Independent sellers and resellers`: Keep pricing competitive across shared listings.
- `Owners and small teams`: Understand profit and daily priorities without hiring an analyst.
- `Growing Amazon businesses`: See product performance, ad health, and store money flow in one place.

Keep this section short; it can be merged into another section if page length is too long.

### Section 9 — Pricing (conditional)

**Headline:** `Straightforward pricing for your Amazon business.`

This wording is more concrete than `Simple plans. Grow at your own pace.`. Do not suggest that pricing is already final.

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

## 8A. Final copy review against the initial HTML page

The initial `index copy.html` already has a solid structure and should be **edited, not rebuilt**. Preserve the existing responsive single-file HTML approach, visual mockups, accessible navigation, FAQ, and example-data labeling unless a separate implementation decision changes them.

### Priority changes for the coding agent

1. **Keep the hero as a direct product introduction.** Current H1 `Know your numbers. Know your next move.` is memorable. The supporting sentence must immediately name pricing, real profit, sales/traffic, advertising, costs, and daily guidance in simple words. Do not put `We don't sell technology` in the hero.
2. **Make the manifesto about the seller, not the tech industry.** Current text is directionally correct, but favor the practical copy in §6. Keep the brand line as a secondary statement and avoid repeating AI/technology criticism elsewhere.
3. **Replace vague section headings with useful business words.** Prefer `Better prices. Clearer profit. Smarter daily decisions.` over `Three things you need. Working together.` Prefer `Know what happened. Know what to do next.` over `Not just another dashboard.`
4. **Say “daily business assistant” once and explain it.** Suggested line: `Think of IQ5 as your daily Amazon business assistant: it helps with your prices, shows what you earn from products and across your store, and points out changes in sales and advertising.` This is a positioning metaphor, not a claim of an AI chat interface or autonomous operations.
5. **Keep the five current business areas visible.** Pricing, Product Profit, Advertising, Money Flow and Store Health must all be represented; Today connects them. Do not make the page seem like a pricing-only product or an inventory management tool.
6. **Use everyday examples before acronyms.** Say `Your ads cost more, but sales haven't grown` before showing `TACoS`. Say `You lost the Buy Box` and explain the consequence. Keep FBA/FBM, ACOS/ROAS, COGS and API terminology out of the hero.
7. **Show the “so what?”** For each insight card, use a consistent sequence: `What happened` → `Why it matters` → `What to check`. Example: `A competitor is selling below your minimum price` → `Chasing them would hurt your margin` → `Keep your limit or review the product`.
8. **Don't overpromise financial accuracy.** Product profit uses recorded costs and seller-provided product costs. Avoid suggesting unknown costs are automatically discovered. Store-level money flow includes settlement fees that are not allocated to a product.
9. **Don't invent automation.** IQ5 automatically reprices. It analyzes ad health and suggests where to review, but does not automatically pause ads, stop selling, change stock orders, or run the seller's whole business.
10. **Keep pricing businesslike.** The initial page's `Pricing details coming soon` is honest. Once approved, plans should show price, store/SKU limits, what is included, and a clear CTA, with no technology-themed plan names.
11. **Fix launch blockers before publishing.** The HTML currently has a placeholder `mailto:REPLACE-WITH-CONTACT-ADDRESS` in the final CTA. Replace it with a real approved signup/contact destination. Confirm other CTAs, domain, company details, and privacy/legal links before launch.

### Preferred customer-language swaps

| Avoid / less useful | Prefer |
| --- | --- |
| AI-powered pricing optimization | Better prices, without blindly chasing the lowest offer |
| Intelligent profitability analytics | See what each product earns and what your store keeps |
| Predictive business intelligence | See where this month's sales are heading |
| Campaign performance classification | See which ads are getting more expensive |
| Advanced pricing rules engine | Prices can go up, down or stay put—within your limits |
| Actionable insights | Know what needs your attention today |
| Unified commerce platform | Your pricing, profit, and daily numbers in one place |
| Optimize operational decision-making | Know what changed and what to check next |
| Your autonomous Amazon agent | Your daily Amazon business assistant |

### Test the page with five seller questions

After reading the hero and the next two sections, a busy Amazon seller should be able to answer without guessing:

- Does this help me stay competitive on price?
- Can it show whether I actually make money?
- Will it explain why sales or ads are performing badly?
- Will I know what to check when I open it each morning?
- What do I need to do to start using it?

If the page cannot answer these quickly, simplify the copy before adding more visuals or features.

## 9. Writing and UX rules

### Use

- `Know your numbers.`
- `Know your next move.`
- `Better prices. Better business.`
- `The lowest price isn't always the best price.`
- `More sales don't always mean more profit.`
- `Know what each product earns—and what your store earns.`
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
- `IQ5 finds the optimal price for maximum daily/store profit` (not a verified current capability)
- `Always win the Buy Box` or `Always undercut competitors`
- `Inventory optimization` or `Restock recommendations` as current features
- `Fully automated store management`
- `Autonomous ad campaign optimization`
- Unexplained acronyms in headlines (ACOS, TACoS, SP-API, COGS). Explain them in supporting content where relevant.

**Language:** English, short sentences, everyday vocabulary. Prefer common business words over product-management terms such as “insights,” “ecosystem,” “intelligence,” and “optimization” when a clearer alternative exists. Direct but not condescending. Speak to a seller as a competent business owner. Avoid marketing hype and unnecessary exclamation marks.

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
- [ ] The hero communicates **pricing + product/store profit + daily business clarity** without AI buzzwords.
- [ ] All five shipped areas are represented: **Pricing, Product Profit, Advertising, Money Flow, Store Health (Sales & Traffic)**.
- [ ] Pricing is positioned as a **lever for profitable selling**, not a race to the lowest price or a guarantee of automatic profit maximization.
- [ ] The copy distinguishes **margin per sale, total product profit over time, and store-level financial performance**.
- [ ] Inventory planning/restock/stock optimization are not advertised as current capabilities.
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

The visitor is not asking how advanced the algorithm is. They want to know whether they are making money **per product and across the store**, whether changing price might help them earn more overall, why a product is struggling, whether advertising is worth the cost, and what they should pay attention to today. Do not promise that IQ5 automatically solves the entire optimization problem; show that it provides pricing automation and the business visibility needed for better decisions.

**IQ5 should feel like the place an Amazon seller opens every morning to understand the business — not another tool that creates more work.**
