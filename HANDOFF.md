# ASAP Labels & Barcoding — Site Handoff

Rebuilt from https://www.asaplabels.com.au/ as a fast, mobile-first, static marketing site
(`index.html` + 5 sub-pages + `styles.css` + `images/`). No build step, no dependencies except Google Fonts.

## Pages
- `index.html` — Home (hero, stats, services, why ASAP, industries, about, capabilities, FAQ, enquiry form, map)
- `labels.html` — Labels (blanks, custom, overprinting + blank label types + custom printing + FAQ)
- `printers.html` — Printers (Toshiba & Zebra, types, resolutions, connectivity + FAQ)
- `software.html` — Software (BarTender — design, automation, management, compliance + FAQ)
- `consumables.html` — Consumables (wax / wax-resin / resin / colour ribbons + blank stock)
- `service.html` — Service & Support

Top nav mirrors the original site's structure: Home · Labels · Printers · Software · Consumables ·
Service · About · Contact (dropdowns flattened into a single-level nav).

## Brand & assets — now using the real ones
- **Logo:** the real ASAP CMYK logo (`images/logo.png`), pulled from the live site, used in the header
  (on white) and footer (on a white chip so it reads on the dark background).
- **Palette:** derived from the logo + their black factory — charcoal `#15171c` base with a CMYK
  magenta accent `#d10a68` and cyan secondary `#0a9bd4` (WCAG-AA contrast on buttons).
- **Photography:** their own real photos, pulled from the live site —
  flexo press printing labels (home hero), colour-swatch fan (labels), real Zebra printers (printers),
  ribbon rolls (consumables), team meeting (why), and the actual Hallam factory building (about).
- **Conversion model:** quote-first — every hero leads with **Request a Quote**, with Call as the
  secondary action (set via `labels.ctaPrimary: "quote"` in the config). The enquiry form is the primary
  conversion; the sticky mobile call bar remains for convenience.

## Real business facts used
- ASAP Labels & Barcoding Pty. Ltd. — Australian-owned manufacturer, **established 1998**.
- **Address:** 35 National Drive, Hallam VIC 3803 · **Phone:** (03) 9708 6733 → `tel:+61397086733`
  · **Email:** sales@asaplabels.com.au
- Products/services and copy taken from every page of the original (labels, blanks, custom, overprinting,
  printers, BarTender software, consumables/ribbons, service) and lightly cleaned.

## Things to CONFIRM before going live
- **[CONFIRM] Opening hours** — set to Mon–Fri 8:30am–5:00pm, closed weekends (industry-typical; the
  original site published none). Update in `configs/asap.json` → `hours`.
- **[CONFIRM] Enquiry form** — wired for [Web3Forms](https://web3forms.com) but not connected. Until a key
  is added it shows a "not connected" notice and falls back to the phone number. Add a free access key in
  `configs/asap.json` → `book.web3formsKey`, then rebuild.
- **No testimonials were invented** — the original had none, so the "Our Capabilities" section uses ASAP's
  own product copy instead of fake reviews.
- **Logo file** — `logo.png` is the low-res web logo from the old site (~1000px). If you have a vector/PNG
  master, drop it in `template/assets/asap/logo.png` and rebuild for a crisper header logo.

## How it was built
Generated from the config-driven template at `../template/`:
`powershell -ExecutionPolicy Bypass -File build.ps1 -Config configs\asap.json`
Edit `configs/asap.json` and re-run to change any copy, colours, hours, pages, or the form key.

Template features added for this B2B build (opt-in, don't affect the trades demos):
`labels.ctaPrimary` (quote-first hero CTAs) and `brand.extraCss` (per-site CSS, e.g. the footer logo chip).

## Tech / SEO
- Semantic HTML5, one `<h1>` per page, per-page meta title/description, canonical, Open Graph + Twitter cards.
- `ProfessionalService` JSON-LD schema filled with the real NAP.
- `tel:`/`mailto:` links, sticky mobile call bar, accessible mobile nav, scroll-reveal with
  reduced-motion support, lazy-loaded Google map of the Hallam address, favicon.
