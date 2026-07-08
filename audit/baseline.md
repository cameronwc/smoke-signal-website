# Baseline Audit — Smoke Signal Website
Date: 2026-07-08 · Commit: 7f2e1ec (main) · Local Lighthouse, headless Chrome, mobile emulation + throttling

## Stack & hosting (confirmed)
- Static multi-page HTML: `index.html` (84 KB, all CSS/JS inline), `faq.html`, `privacy.html`. No bundler, no framework.
- Hosting: GitHub Pages via `.github/workflows/deploy.yml` (validate → lighthouse → deploy). Custom domain `usesmokesignal.com` via `CNAME`.
- CI gates: `html-validate` on all 3 pages; Lighthouse CI with **performance category OFF** (disabled in commit 13618af because three.js trips it), a11y/best-practices/SEO ≥ 0.9.
- External deps at runtime: Google Fonts (Inter + JetBrains Mono), three.js 0.160 from jsdelivr (hero ridgeline, lazy-imported ES module), Buttondown embed-subscribe endpoint for the waitlist. CSP header present and scoped to exactly these origins.
- Untracked scratch file `concept-preview.html` in repo root (not deployed; not in git).

## Lighthouse baseline (mobile, throttled)

| Page | Perf | A11y | Best Practices | SEO | LCP | CLS | TBT |
|------|-----:|-----:|---------------:|----:|----:|----:|----:|
| `/` | **58** | 100 | 100 | 100 | 3.1 s | 0 | 2,330 ms |
| `/faq.html` | 100 | 100 | 100 | 100 | 0.8 s | 0 | 0 ms |
| `/privacy.html` | 100 | 100 | 100 | 100 | 0.6 s | 0 | 0 ms |

Homepage perf drivers: 5.2 s of main-thread scripting (three.js raymarch hero: module download 255 KB → ~159 KB unused, shader compile, per-frame work), render-blocking Google Fonts CSS. CLS is already 0; FCP/LCP/TTI all gated on script work + font CSS.

## Technical SEO inventory (verified in-repo)
- **JSON-LD present on all 3 pages.** `/`: Organization + WebSite + SoftwareApplication + Product (Tag) + Product (Pocket). `/faq.html`: FAQPage (14 Q&A) + Organization + BreadcrumbList. `/privacy.html`: Organization (+WebPage).
- **Gaps in schema:** Products have **no `offers`** (no price/priceCurrency/availability = PreOrder), no Group Kits Product at all, Organization has no `sameAs`.
- `robots.txt`: present, allows all + AI crawlers explicitly, references sitemap. ✓
- `sitemap.xml`: present, all 3 pages, lastmod 2026-06-16. ✓
- `llms.txt`: present and good (but says "iPhone app", $ prices, "coming soon for iOS").
- Canonicals: all 3 pages, correct. ✓ Unique titles + descriptions per page. ✓ OG + Twitter cards on all 3 pages. ✓
- No `noindex` anywhere. ✓
- No `<img>` elements at all — every visual is inline SVG with `aria-hidden="true"`; og-image.png/logo.png used only in meta/schema. Alt-text requirement is vacuously satisfied.
- html-validate: clean on all 3 pages.

## Waitlist plumbing (verified)
- Modal on `index.html` only; posts `email=` to `https://buttondown.com/api/emails/embed-subscribe/smokesignal`.
- Client-side validation, disabled-button pending state, error state with retry, success state referencing double-opt-in confirmation email. Esc-close, overlay-close, focus restore on close. No focus **trap** (Tab can leave the dialog while open).
- FAQ page has **no modal/form** — its CTA links to `index.html#get-started`, which lands on the CTA section and requires a second click.

## Em dashes (constraint #2 — pending confirmation)
- `index.html`: 26 · `faq.html`: 47 · `privacy.html`: 20. Total **93**, including `<title>`, meta description, OG/Twitter descriptions, JSON-LD text, and body copy on all pages.

## Content facts (verified)
- No Meshtastic mention anywhere in the repo (note: checked-in CLAUDE.md *prohibits* naming it).
- Life-safety disclaimer present twice on `/` (features + footer) and in FAQ + schema. ✓
- No founder story, no field-test/range content anywhere on `/`. FAQ has an honest range answer (kilometre-scale, terrain caveats) but no founder narrative and no field-tested numbers matching the 1.5–2 mi / 3.5–4+ mi ground truth.
- Two-device rule: answered on FAQ ("Does everyone in my group need a device?") but **absent from the homepage**.
- Devices: Tag $99, Pocket $199, Group Kits "2-PACK / 4-PACK · COMING SOON" with no price. All three marked COMING SOON; no kit-first merchandising.
- Platform messaging inconsistent: `index.html` says "Coming soon to iOS & Android" and schema says "iOS and Android"; `faq.html`, `privacy.html`, `llms.txt` say "iPhone app" / "coming soon for iOS". Footer spec block: iOS 18.2+, Android "Coming soon".
