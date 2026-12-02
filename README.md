# HSC Result 26

Free guide to the HSC Result 2026 for Bangladesh students — how to check
HSC, Alim and HSC (BM/Vocational) results with marksheet on the official
portals, by SMS to 16140, board-wise statistics, grading scale, the
board challenge (re-scrutiny) result and the supplementary exam.

## Honesty rules

- GUIDE ONLY: this site never shows a result. The check form redirects
  visitors to the official portals (educationboardresults.gov.bd,
  eduboardresults.gov.bd) and builds the SMS text. It never fetches,
  calculates or displays any result.
- No fake reviews — only a review form that shows a thank-you and stores
  nothing server-side.
- HSC 2026 was published on 31 October 2026 at 11:00 AM. All statistics
  shown are the published 2026 figures.
- The re-scrutiny result (23 November 2026, 3:00 PM) uses the boards'
  corrected figures: 23,145 results changed, 5,548 newly passed,
  1,620 new GPA-5.
- The supplementary exam result date (around 26 December 2026) is
  expected, as announced — not confirmed.
- No emoji anywhere — inline SVG icons only.

## Build

Run `python3 build.py` to regenerate every page. Images are generated
with `python3 gen_images.py` (Pillow).

## Files

- 21 HTML pages (index + check-online + check-sms + marksheet + boards
  + 11 board pages + grading + board-challenge + supplementary + faq
  + developer)
- `js/script.js`, `images/favicon.png`, `images/preview.jpg`
- `sitemap.xml`, `robots.txt`, `humans.txt`, `manifest.json`

## Deploy

Base URL assumed: https://spsiamahmed.github.io/hsc-result-26 — confirm at deploy time and update BASE in
build.py if the live URL differs. Google Search Console verification
meta tag is a TODO comment in every page head (add before upload).
