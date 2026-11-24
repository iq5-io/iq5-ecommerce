# Design language — product page

The page (`index.html`) is built to this document.

## 1. The idea

**Simple, clear, premium.** A light, open page with one strong accent colour, large calm type and a few precise
product glimpses. The visitor should understand in five seconds: *it prices my products within my limits, shows what
I really keep, and tells me what needs me.*

## 2. Website and portal stay separate

The website explains outcomes; it does not copy portal screens or map the portal's pages. Its visuals are small,
purpose-built example cards (a price on its limits band, a profit receipt, two insights), never screenshots, full
charts or dashboards. The hero shows one product's whole story; the three pillars below show each capability on its
own, with different examples, so no picture appears twice.

## 3. Colour

One accent on white. Colours are tokens at the top of the `<style>` block.

| Role | Token | Value | Use |
|---|---|---|---|
| Accent | `--brand` | `#1D4ED8` cobalt | Buttons, headline accent, links, icons |
| Accent, deep | `--brand-deep` | `#132F7E` | Closing band gradient, text on soft blue |
| Accent, soft | `--brand-soft` | `#EAF0FE` | Chips, highlighted rows |
| Ink | `--ink` | `#14213D` navy | Text (never pure black) |
| Muted | `--muted` | `#5E6A7D` | Secondary text |
| Line | `--line` | `#E5E9F0` | Dividers, borders |
| Tint | `--surface-2` | `#F5F7FB` | Alternate section background |
| Good / bad / warn | `--good`, `--bad`, `--warn` | green, red, amber | Only for money up/down and small signal dots |

The hero's Smart pricing card is the one dark surface (navy gradient); everything else is white, the tint or soft blue.

## 4. Type, spacing, shape

- **Font:** Geist (Google Fonts), weights 400–600, tabular numbers for figures.
- **Type roles:** display (hero headline), headline (section titles), title, subtitle, body-l, body, label, caption.
  Use a role, not a new size.
- **Spacing:** 8-point scale (`--s-1` … `--s-12`); every section has the same padding (`--section`).
- **Shape:** corners 8 / 12 / 16 px and pill buttons. Small example cards may be rounded; sections never sit inside big
  rounded panels.

## 5. Icons

- One style: blue line icons in a white box with a thin blue-grey border and a faint shadow.
- **Feature icons** (pillars): 48 px rounded square. **People** (team roles): 48 px circle. **Small facts** (strip under
  the hero, team note): 32 px circle.
- The audience label above the headline is a white pill with a small shopping-bag icon in a soft-blue circle.

## 6. Layout and rhythm

- Full-width sections, open content separated by space and thin lines; white and tint backgrounds alternate.
- Full-width sections centre their heading; two-column sections put the heading on the left. No small labels above
  headings, and one big headline per screen.
- **Hero:** text left (pill, headline, one-line description, two buttons, one trust line); right, three layered example
  cards about one product, reading top-left to bottom-right: Smart pricing (navy), Real profit (white receipt), Daily
  insights (soft blue), joined by one dotted connector. Up to 1100 px wide the hero stacks: text above, cards centred
  below; on phones the cards stack without overlaps.
- **Pillar examples** share one language: rows with one tinted row for the point that matters (pricing timeline,
  products that earn with one losing and one flagged, a problem with its indented answer).
- **"One tool instead of three":** three dashed tool boxes joined by lines into one card.
- **Closing band:** full-width blue, headline, one line, one button. **Footer:** © line and legal links only.

## 7. Motion

None in the content. Only the menu opening, the header line on scroll and the top-bar button turning solid blue after
the hero. Smooth scrolling is off when the visitor reduces motion.

## 8. Accessibility and responsive

- One `h1`, landmarks, visible focus, a skip link, labelled example visuals (`role="img"` and an `aria-label` that
  says the figures are examples).
- Menu button with `aria-expanded` below 960 px; the current section is highlighted in the menu.
- No horizontal scroll from 360 px up.
