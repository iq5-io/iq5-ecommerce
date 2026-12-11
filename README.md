# iq5-ecommerce

The public one-page marketing site: smart pricing, real profit and daily insights for Amazon sellers.

`index.html` is the site, with `privacy.html` and `terms.html` beside it: static HTML with inline CSS and a few lines of JS (mobile menu, header on scroll, current
section in the menu). No build step; open the file or serve the folder with any static host. The hero drawing is
inline SVG in `index.html`, one for desktop and one for phones; its rules are in the design language's "Hero drawing".

The message follows `website-brief.md`; the look follows `website-design-language.md`; the product is **Margiro**,
and why is in the product overview's "Brand name" section. All three are in the AmazonSp project's
`app.workspace/business-plan/`.

## Before launch

- **Domain.** The site uses margiro.com: the page at `https://margiro.com/` (canonical and Open Graph URL), the
  platform at `app.margiro.com` ("Get started" goes to `/signup`, "Log in" to `/login`, the portal's routes; every
  such link is commented out until the portal runs there: search the pages for `app.margiro.com`). Emails
  are the company's `@iq5.io` addresses, the same as on iq5.io (`info@` in the FAQ; `privacy@`, `support@`,
  `compliance@`, `legal@`, `security@` in the legal pages). The domain is registered at Namecheap, with its DNS to be
  served by Route 53. Still to do: host the portal at `app.margiro.com` and clear the trademark (EUIPO, USPTO).
- **Legal pages.** `privacy.html` and `terms.html` carry the Amazon-approved policy text (version 1.0, January 2025)
  in this site's design, with the brand name Margiro in the text and the company's `@iq5.io` emails. The footer of every page
  names the operator as Amazon sees it: IQ5 B.V., its address, KvK and VAT number. The
  privacy policy adds a Cookies section (no session-tracking, analytics or advertising cookies). Keep the rest of the
  wording, the date and the version as on iq5.io (the site Amazon knows), and confirm the renamed pages with Amazon,
  where the app is registered under the old name.
- **Pricing.** No approved plans: the FAQ and the closing band say plans are based on how many products you reprice
  and are coming soon.
- **Brand assets.** The logo is the "Split M": an M in two solid pieces, ink on the left and a taller cobalt piece on
  the right (the gap is the margin), beside "margiro" in lowercase Geist semi-bold (header, the "One tool" card, legal
  pages, favicon). The logo files are in `brand/`: SVG (the master) and PNG with a transparent background, each in
  full colour, white (for dark backgrounds) and one colour (SVG); `favicon.ico` and `apple-touch-icon.png`. The
  wordmark in the files is drawn as outlines, so it needs no font installed. A designer can refine it for launch;
  add an Open Graph image.
- **Social proof.** Add a real seller quote or a real count once there are early users; nothing invented.
