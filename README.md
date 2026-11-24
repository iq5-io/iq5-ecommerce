# iq5-ecommerce

The public one-page marketing site: smart pricing, real profit and daily insights for Amazon sellers.

`index.html` is the site, with `privacy.html` and `terms.html` beside it: static HTML with inline CSS and a few lines of JS (mobile menu, header on scroll, current
section in the menu). No build step; open the file or serve the folder with any static host.

The message follows `docs/website-brief-v3.md`; the look follows `docs/design-language.md`. The product is
**Margiro**; why is in the product overview's "Brand name" section.

## Before launch

- **Domain.** The site uses margiro.com: the page at `https://margiro.com/` (canonical and Open Graph URL), the
  platform at `app.margiro.com` ("Get started" goes to `/signup`, "Log in" to `/login`, the portal's routes), and
  emails at `@margiro.com` (`info@` in the FAQ; `privacy@`, `support@`, `compliance@`, `legal@`, `security@` in the
  legal pages). Register the domain, set up those mailboxes, and host the portal at `app.margiro.com`. Clear the
  trademark (EUIPO, USPTO) before launch.
- **Legal pages.** `privacy.html` and `terms.html` carry the Amazon-approved policy text (version 1.0, January 2025)
  in this site's design, with the brand name Margiro in place of the company name and the margiro.com emails. The
  privacy policy adds a Cookies section (no session-tracking, analytics or advertising cookies). Keep the rest of the
  wording as approved, and confirm the renamed pages with Amazon, where the app is registered under the old name.
- **Pricing.** No approved plans: the FAQ and the closing band say plans are based on how many products you reprice
  and are coming soon.
- **Brand assets.** The logo is the "Split M": an M in two solid pieces, ink on the left and a taller cobalt piece on
  the right (the gap is the margin), beside "margiro" in lowercase Geist semi-bold (header, the "One tool" card, legal
  pages, favicon). The logo files are in `brand/`: SVG (the master) and PNG with a transparent background, each in
  full colour, white (for dark backgrounds) and one colour (SVG); `favicon.ico` and `apple-touch-icon.png`. The
  wordmark in the files is drawn as outlines, so it needs no font installed. The concepts are in
  `docs/logo-concepts-v*.html` (chosen: v7, option 1). A designer can refine it for launch; add an Open Graph image.
- **Social proof.** Add a real seller quote or a real count once there are early users; nothing invented.

## Docs

`docs/` holds the working files: the message brief (`website-brief-v3.md`), the design language
(`design-language.md`), and earlier briefs and reviews kept for reference. It is not published with the page.
