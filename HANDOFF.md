# ASAP Labels & Barcoding — Site Handoff

Rebuilt from https://www.asaplabels.com.au/ as a fast, mobile-first, static marketing site
(`index.html` + 3 sub-pages + `styles.css` + `images/`). No build step, no dependencies except Google Fonts.

## Pages
- `index.html` — Home (hero, stats, services, why ASAP, industries, about, capabilities, FAQ, enquiry form, map)
- `labels.html` — Labels (blanks, custom, overprinting + blank label types + custom printing + FAQ)
- `printers.html` — Printers & Software (Toshiba/Zebra, BarTender, consumables/ribbons + FAQ)
- `service.html` — Service & Support

## Real business facts used (from the existing site)
- Australian-owned manufacturer, **established 1998** (ABN/legal name: ASAP Labels & Barcoding Pty. Ltd.)
- **Address:** 35 National Drive, Hallam VIC 3803
- **Phone:** (03) 9708 6733 → `tel:+61397086733`
- **Email:** sales@asaplabels.com.au
- Products: blank labels (direct thermal / thermal transfer / laser sheets), custom labels
  (full-colour digital + up to 8-colour flexo, varnishes/laminates/foils), overprinting & barcoding,
  Toshiba & Zebra printers, BarTender software, ribbons/consumables, in-house service.
- Industries: transport & logistics, manufacturing, retail, healthcare, food & beverage, etc.
- Brand pillars kept verbatim in intent: Label Experts · Personal Service · Fast Turnaround.

## Things to CONFIRM before going live
- **[CONFIRM] Opening hours** — set to Mon–Fri 8:30am–5:00pm, closed weekends (industry-typical; the
  original site did not publish hours). Update in `configs/asap.json` → `hours`.
- **[CONFIRM] Enquiry form** — wired for [Web3Forms](https://web3forms.com) but not connected. The form
  currently shows a "not connected" notice and falls back to the phone number. Add a free access key in
  `configs/asap.json` → `book.web3formsKey`, then rebuild. Until then, all CTAs still work (call/email).
- **Stock photography** — hero/why/about and sub-page images are royalty-free Unsplash placeholders chosen
  to fit (quality control, in-house team, warehouse stock, colour packaging, printer). Swap for real ASAP
  factory/product photos when available (drop into `template/assets/asap/` and rebuild).
- **Reviews/testimonials** — none were on the original site, so **no testimonials were invented**. The
  "Our Capabilities" cards use ASAP's own product copy instead of fake reviews.
- **Logo** — rendered as a two-tone "ASAPLabels & Barcoding" wordmark. Drop a real logo file in and set
  `brand.logoImg` in the config to use it instead.

## How it was built
Generated from the config-driven template at `../template/`:
`powershell -ExecutionPolicy Bypass -File build.ps1 -Config configs\asap.json`
Edit `configs/asap.json` and re-run to change any copy, colours, hours, or the form key.

## Tech / SEO
- Semantic HTML5, one `<h1>` per page, meta title/description, Open Graph + Twitter cards.
- `ProfessionalService` JSON-LD schema filled with the real NAP (name/address/phone).
- `tel:`/`mailto:` links, sticky mobile call bar, accessible mobile nav, scroll-reveal with
  reduced-motion support, lazy-loaded Google map of the Hallam address, favicon.
- Brand palette: navy `#0e2740` + orange accent `#f26a1b` (WCAG-AA contrast).
