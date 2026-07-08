# Pre-Launch Pass — Final Report
Date: 2026-07-08 · Branch: `feat/prelaunch-conversion-seo` (local commits only, **not pushed**)
Baseline: `audit/baseline.md` · Findings: `audit/findings.md` · Messaging: `audit/messaging.md` · Perf detail: `audit/perf.md`

## Lighthouse: before → after (mobile, throttled, local)

| Page | Perf | A11y | Best-Pr | SEO | LCP | CLS |
|---|---|---|---|---|---|---|
| `/` | 58 → **100** | 100 → 100 | 100 → 100 | 100 → 100 | 3.1 s → **1.1 s** | 0 → 0.005 |
| `/faq.html` | 100 → 100 | 100 | 100 | 100 | 0.9 s | 0 |
| `/privacy.html` | 100 → 100 | 100 | 100 | 100 | 0.6 s | 0 |
| `/field-notes/` (new) | 100 | 100 | 100 | 100 | 0.6 s | 0 |
| 3 field-notes posts (new) | 100 | 100 | 100 | 100 | 0.6 s | 0 |

(Homepage perf measured 97 and 100 across two runs; both clear the ≥95 target. TBT 2,330 ms → 210 ms.)

## Changelog by phase

**Phase 2 — copy & structure** (`910e0c0`)
- "A Year of Building" founder section (`#field-test`): first-person Cameron Cooper story, field-report readout (1.5–2 mi P2P / 3.5–4+ mi with relay / terrain + LOS dependent / SoCal chaparral), labeled photo placeholders, section CTA
- Two-Device Rule callout under How It Works; Tag-texts-through-phone / Pocket-never-required clarified in 4 places
- Devices restructured kit-first: Trail Leader Package $360 ("Most Popular", "Save $136 vs. buying all four separately ($496)"), Group Kit $189 (two-person starter), Tag/Pocket demoted to "Add to your group"
- Proof bar now fact-only chips (measured ranges + caveat line, encrypted, no subscription, iOS & Android)
- Hero sub rewritten to concrete payoffs; "Get the Tracker" → "See the Devices"
- 93 em dashes removed across all rendered copy, titles, meta, OG/Twitter
- Platform unified to iOS & Android everywhere (was "iPhone app / coming soon for iOS" on 3 surfaces)
- FAQ: range answer in tested miles, kit SKUs with prices, new license question (2.5), footer requirements updated
- privacy.html: platform-neutral wording, Last-updated bumped, nav aria-label

**Phase 3 — conversion system** (`46ac8d4`)
- Sticky mobile CTA bar (post-hero, dismissible per session, safe-area aware, 44 px targets)
- Modal focus trap (Tab/Shift-Tab cycle); Esc/overlay/restore already present
- `index.html#join` deep link opens the modal; FAQ + privacy CTAs now one click from signup (was two); native anchor fallback for no-JS
- `track()` funnel hooks: Modal Open → Submit → Success/Error

**Phase 4 — schema** (`91f512f`)
- `Offer` (price, USD, `PreOrder`) on all four SKUs; kit Products added; two-device requirement stated in device descriptions; `founder` on Organization; JSON-LD em-dash free. All blocks parse as valid JSON

**Phase 5 — field notes** (`c5c83af`)
- `/field-notes/`: listing + 3 cornerstone posts (range field report, two-device rule, license explainer)
- Each: unique title/desc ≤ limits, canonical, OG/Twitter, Article + BreadcrumbList JSON-LD, byline, internal links to `/#devices` and siblings; dependency-free (no three.js/CDN fonts)
- sitemap.xml: 7 URLs, lastmod bumped; footer cross-links on all pages; llms.txt rewritten (kits, platforms, field facts, license)

**Phase 6 + 8 — performance & analytics** (`ac05ece`)
- three.js deferred to `load` + idle (was competing with LCP); fonts non-blocking; jsdelivr preconnect removed
- CI perf category gate restored at 0.85 (was fully off since 13618af)
- Plausible snippet ready-to-enable (commented, with CSP instructions); .env.example updated to reality

**Phase 9 — QA & docs** (this commit)
- Em-dash grep: 0 across all HTML, llms.txt, robots.txt
- All internal anchors and cross-page links verified; JS syntax node-checked; html-validate clean on 7 files
- CLAUDE.md rewritten (was describing the pre-redesign single-page iOS-app site); encodes content rules: no Meshtastic, no em dashes, conditional range claims, kit pricing table, keep-in-sync checklist

## Acceptance criteria

**Conversion**
- [x] Founder "A Year of Building" + honest field-test range section live
- [x] Two-device rule explained (How It Works callout + Devices intro + FAQ + schema)
- [x] Group Kits merchandised with real prices; Trail Leader is the "Most Popular" anchor
- [x] Primary CTA at hero, after proof, after hardware, final section; sticky on mobile; secondary CTAs land somewhere real
- [x] Waitlist modal verified: success/error states, double-opt-in copy, focus trap (code-level; see "Owner verification" below)
- [x] Objection map fully answered on-page incl. new license FAQ; life-safety disclaimer intact in 4+ places

**SEO foundation**
- [x] All 7 indexable pages: unique title, description, canonical, OG + Twitter, valid JSON-LD
- [x] Organization + Product/Offer (PreOrder, USD, real prices) + FAQPage + Article schema; all blocks parse
- [x] robots.txt + sitemap.xml cross-referenced; no noindex; no `<img>` without alt (site has zero `<img>`); Lighthouse SEO 100 everywhere

**Performance / A11y / Brand**
- [x] LCP 1.1 s < 2.5 s; CLS 0.005 < 0.1; TBT 210 ms; Perf ≥ 95 and A11y 100 on every page
- [x] Zero em dashes in rendered copy and meta/OG (en dashes retained only in numeric ranges, per your own usage)
- [x] Voice outdoors-literate; no Meshtastic mention anywhere; no invented testimonials/scarcity; placeholders clearly labeled

## Owner verification before merge (things only you can do)
1. **Live waitlist test:** submit a real email on the deployed preview and confirm the Buttondown double-opt-in mail arrives (I verified request wiring and all UI states, not Buttondown's side)
2. **Supply photos:** founder photo + field-test shots for the two labeled placeholders in `#field-test`
3. **Rich Results Test:** run https://search.google.com/test/rich-results on the deployed `/` and `/faq.html` (requires a public URL; schema validates locally as JSON and follows the documented shapes)
4. **OG preview:** paste the deployed URL into a Slack/iMessage/X composer to eyeball og-image rendering

## Open decisions / backlog (not blocking)
1. Organization `sameAs`: give me confirmed GitHub/social profile URLs and I'll add them
2. Plausible: create the account, then uncomment the snippet + extend CSP (2-line change, documented in place)
3. Android minimum version: footer says "Supported at launch"; add a number when one exists
4. `concept-preview.html` sits untracked in the repo root; delete or move it
5. At launch: swap waitlist CTAs for store links (`.env.example` documents the swap points)
