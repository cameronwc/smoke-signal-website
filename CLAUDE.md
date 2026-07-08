# CLAUDE.md — Smoke Signal Website

Context file for Claude instances working on this repo.

---

## Project Overview

Marketing site for **Smoke Signal**, an off-grid group-communication product: branded LoRa mesh devices (Tag, Pocket, and kits) paired with an app for iOS and Android. Pre-launch; the site's one conversion goal is **email waitlist signups** (Buttondown, double opt-in). Static multi-page HTML deployed to GitHub Pages.

**Live URL:** https://usesmokesignal.com/ (custom domain via `CNAME`)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | Static HTML pages; each page inlines its own CSS/JS. No bundler, no framework |
| Hero visual | three.js 0.160 from jsdelivr, lazy-initialized after `load` + idle; degrades to CSS hero on reduced-motion / no WebGL / CDN blocked |
| Waitlist | Buttondown embed-subscribe endpoint (`smokesignal` newsletter), POSTed from the modal in `index.html` |
| Analytics | None enabled. `track()` funnel hooks are wired in `index.html`; a commented Plausible snippet in `<head>` enables them |
| Hosting | GitHub Pages via GitHub Actions |
| CI | `html-validate` on all pages + Lighthouse CI (performance ≥ 0.85, accessibility / best-practices / SEO ≥ 0.9) |

---

## File Structure

```
.
├── index.html                          # Landing page (hero, features, how-it-works, field report, devices, use cases)
├── faq.html                            # FAQ with FAQPage JSON-LD (keep visible answers and schema in sync)
├── privacy.html                        # Privacy policy
├── field-notes/                        # Content/SEO section: field-test writeups + buyer education
│   ├── index.html
│   ├── how-far-does-off-grid-mesh-reach.html
│   ├── the-two-device-rule.html
│   └── do-you-need-a-license-for-off-grid-mesh.html
├── robots.txt / sitemap.xml / llms.txt # Cross-referenced; update sitemap + llms.txt when pages change
├── logo.png / og-image.png / icon.svg  # Brand assets (og-image is 1200x630)
├── CNAME                               # usesmokesignal.com
├── audit/                              # Pre-launch audit docs (baseline, findings, messaging, perf, final report)
└── .github/workflows/deploy.yml        # Validate -> Lighthouse -> Deploy
```

---

## Workflow

1. **Branch from `main`** — naming: `fix/`, `feat/`, `chore/`, `docs/`
2. **Edit pages directly** — CSS in each page's `<style>` block, JS at the bottom of `<body>`. No external CSS/JS files unless explicitly requested
3. **Validate locally before committing:**
   ```bash
   npx html-validate index.html faq.html privacy.html field-notes/*.html
   ```
4. **Commit, push, PR against `main`.** CI must pass before merge

---

## Content Rules (non-negotiable)

- **No mention of Meshtastic.** We do not have the legal right to use the name. Say "LoRa radio", "mesh radio", or "off-grid mesh" instead
- **No em dashes anywhere** — body copy, `<title>`, meta descriptions, OG/Twitter tags, JSON-LD text. Use commas, colons, or periods. QA: `grep -c "—" <files>` must return 0 (en dashes in numeric ranges like "1.5–2 mi" are allowed)
- **Range claims are conditional, always.** The only citable numbers are the field-tested ones: 1.5–2 mi peer to peer, 3.5–4+ mi with a relay, and they must appear with "terrain and line-of-sight dependent" (or equivalent). Never quote a bare range number
- **The two-device rule must stay explicit.** Radios talk to radios; one device is useless alone. Merchandising is kit-first for this reason
- **Life-safety disclaimer must never be weakened:** not a satellite messenger, does not contact 911, Group Alert reaches only group members in radio range
- **Platforms: iOS and Android, both at launch.** iOS requirement is 18.2+; do not state an Android version number (none announced)
- **Privacy-forward messaging:** no accounts, no cloud, no tracking, data stays on device
- **No invented testimonials, review counts, or fake scarcity.** Photo placeholders stay clearly-labeled placeholders until real photos ship
- Voice: confident, terse, outdoors-literate (bearings, contour intervals, ridgelines). Never tactical/prepper

## Pricing (announced; do not change without owner approval)

| SKU | Price | Notes |
|---|---|---|
| Trail Leader Package | $360 | 3 Tags + 1 Pocket, "Most Popular", may cite "Save $136 vs. buying all four separately ($496)" |
| Group Kit | $189 | 2 Tags, two-person starter; do NOT print a savings claim (only $9) |
| Smoke Signal Tag | $99 | Texts through the phone app; no screen |
| Smoke Signal Pocket | $199 | Adds built-in screen + dramatically longer range; never required for messaging |

All availability is pre-launch / waitlist. **No payment or deposit flows** without explicit owner approval.

---

## Keep-in-sync checklist

When copy or SKUs change, update all of:
1. Visible page copy
2. JSON-LD (index `@graph` Products/Offers; faq FAQPage answers must match visible answers verbatim-ish)
3. `llms.txt`
4. `sitemap.xml` lastmod (and entries, if pages were added)

## Accessibility (CI-enforced, plus conventions)

- Contrast tokens are pre-verified: `--text-mid`/`--text-low` are AA on `--bg`; reuse them instead of new grays
- One `h1` per page; no skipped heading levels; landmarks (`<main>`, `<nav aria-label>`); skip link on every page
- Every `<button>` has explicit `type`; decorative SVG gets `aria-hidden="true"`
- The waitlist modal traps focus, closes on Esc/overlay, restores focus; keep it that way
- `prefers-reduced-motion` disables reveal animations, counters, particles, and the WebGL hero

## Performance

- Homepage budget: LCP < 2.5 s, CLS < 0.1, Lighthouse perf ≥ 95 local (CI gate 0.85)
- three.js must never load before `window.load` + idle; fonts stay non-blocking
- field-notes pages are dependency-free by design; keep them that way

---

## Known Issues / Backlog

Track issues in Linear under the Smoke Signal team. Open items:
- Founder + field-test photos are placeholders (owner will supply; unbranded sample-device photos exist but are not used)
- Organization JSON-LD has no `sameAs` (needs confirmed social/GitHub profiles)
- Plausible analytics ready but not enabled (needs account)
- Store links replace waitlist CTAs at launch (see `.env.example`)
