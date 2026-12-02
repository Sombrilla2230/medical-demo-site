# Saltbush Medical: GP clinic lead-gen demo

A plain HTML demo website for a fictional Sydney GP clinic, plus a `/pitch/` page that sells the website + Meta ads + HotDoc system to medical centres. Built by Sombrilla Digital.

- `public/index.html`: the clinic site. Styles in `public/assets/site.css`.
- `public/pitch/index.html`: the sales page (noindexed). Contact buttons call or email Jenny.
- Hosted on Netlify from `main` (see `netlify.toml`, no build step). Push to `main` and Netlify redeploys.

## Rebrand it for a real clinic

1. Replace the name, address, phone, hours, doctors, fees and FAQs in `public/index.html` (also the JSON-LD block in the `<head>` and `public/llms.txt`).
2. Replace the photos in `public/img/` (same names, 480 and 960 px wide WebP).
3. Booking: paste the clinic's HotDoc **Lightbox** widget code (HotDoc Dashboard > Bookings > Widgets) and point every `data-book` button at it. Remove the demo `<dialog id="book">` and its script. For a single doctor's button, generate a "One practitioner" widget.
4. Remove the demo banner and `noindex`, and change `robots.txt` to allow crawling.
5. Analytics: add GA4. Booking taps fire `book_online_click`, phone taps `call_click`. Meta may restrict Lead/Schedule events on health sites, so ads optimise for landing page views and bookings are checked in HotDoc reports.

## Ahpra checklist (National Law s133)

No testimonials about clinical care (service comments only), no guaranteed outcomes, terms on any offer or "free" item, "Dr Name (General Practitioner)" titles, no "specialist" unless registered as one. The clinic approves every page and ad.
