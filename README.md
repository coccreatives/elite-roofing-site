# Elite Roofing — Roofing Landing Page

Elementor-ready HTML build of the Elite Roofing landing page.

## Files
- `index.html` — the full page (open directly in a browser, or paste into an Elementor HTML widget after swapping asset paths to your media library URLs)
- `assets/` — video, images, and icons referenced by index.html

## Assets
Everything the page needs is in `assets/` — no external image dependencies.
Fonts load from Google Fonts (Inter, Istok Web, Noto Sans Thai).
`assets/logo-mark.png` is the Elite Roofing house icon, cut from the client logo
with a transparent background so it drops onto both the white nav bar and the
dark footer.

## Lead capture popup
Every "Get My Free Guide" / "See If I Qualify" button opens the on-brand lead
modal (name, phone, email, postcode). It currently shows a front-end success
state only — wire the submit handler near the bottom of the `<script>` block
(look for `rlModalForm`) to a real endpoint (Formspree, Zapier, EmailJS, your
CRM, etc.) so submissions actually reach the inbox before this goes live.

## Contact details used on this build
- Phone: +44 7526 332345
- Email: seanwelsh1920@gmail.com

## Elementor notes
- Paste into an HTML widget, set section padding to 0, column width 100%.
- The section containing the widget must NOT have `overflow: hidden`
  (it breaks the sticky scroll-scrub process section).
- Scrub speed: change `height: 400vh` on `.rl-process-scroll` (more = slower).
