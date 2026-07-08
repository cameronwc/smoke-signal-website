# Findings — ranked by conversion impact → SEO impact → effort
Date: 2026-07-08 · Baseline: `audit/baseline.md`

## P0 — Conversion (do first)

### F1. No founder story or field-test proof anywhere (Gap 1) — HIGH impact, MED effort
The homepage is a polished UI mockup with zero real-world evidence and no human behind it. The "is this vaporware?" objection is completely unanswered. FAQ's range answer is honest but generic ("a kilometre or two") and doesn't carry the founder's actual field numbers (≈1.5–2 mi P2P, 3.5–4+ mi with relay, SoCal chaparral).
**Fix:** Add "A year of building" founder section + field-test range block with conditional numbers. Needs real photos from Cameron or ships photo-less (no fakes).

### F2. Two-device rule absent from homepage (Gap 2) — HIGH impact, LOW effort
A cold buyer can mentally order one $99 Tag and get a paperweight. Only the FAQ explains it. Nothing near How It Works or the Devices section says "you need two or more."
**Fix:** Plain-language explainer near How It Works step 1 and in the Devices section intro.

### F3. Group Kits unmerchandised (Gap 3) — HIGH impact, LOW effort (blocked on kit prices)
Kits are listed third, price-less ("2-PACK / 4-PACK"), with the same COMING SOON tag as everything else. They are the natural answer to F2 and the AOV lever, and they're the weakest card on the page.
**Fix:** Kit-first card order, real 2-pack/4-pack prices, frame Tag/Pocket as "add to your group." **Blocked on Decision 2 (kit pricing).**

### F4. FAQ → waitlist funnel requires a page hop + second click — MED impact, LOW effort
FAQ CTA links to `index.html#get-started`; user lands on a section, then must click again to open the modal. Every extra click sheds signups from the page that pre-sold them hardest.
**Fix:** Either a `?join=1` / `#join` param that auto-opens the modal on arrival, or an inline email form on the FAQ CTA block.

### F5. "Get the Tracker →" dead-ends at COMING SOON cards — MED impact, LOW effort
Final-CTA secondary button anchors to `#devices`: three cards, all COMING SOON, no action available. Confirmed dead-end per brief.
**Fix:** Point it somewhere useful (device comparison + waitlist entry) or relabel ("See the Devices") once Devices section carries its own CTA.

### F6. No sticky mobile CTA; primary CTA appears at hero and footer only — MED impact, LOW effort
Between hero and final CTA (~5 screens on mobile) the only persistent entry is the nav "Get Notified" button, which is small. Brief calls for CTA at hero, after proof, after hardware, sticky on mobile.
**Fix:** Repeat primary CTA after founder/proof section and after Devices; add sticky mobile bar (respect safe-area, dismissible).

### F7. Platform messaging is inconsistent (iOS-only vs iOS & Android) — MED impact, LOW effort
Homepage + its schema say "iOS & Android"; FAQ, privacy, and llms.txt say "iPhone app / coming soon for iOS." Footer says iOS 18.2+, Android coming soon. Inconsistency reads as sloppiness and risks Android waitlist churn either way. **Blocked on Decision 4.**

## P1 — SEO foundation

### F8. Product schema has no `offers`; Group Kits have no Product node — HIGH SEO impact, LOW effort
Tag/Pocket Product nodes lack `offers` (price, `priceCurrency`, `availability: PreOrder`), so no rich-result eligibility; prices only live in description prose. Kits missing entirely. **Kit offer blocked on Decision 2.**

### F9. Organization schema has no `sameAs` — LOW impact, LOW effort
Add GitHub/social profiles when confirmed. Also `logo.png` is 166 KB PNG; fine for schema, but worth an optimized pass.

### F10. Em dashes in title/meta/OG/JSON-LD and body — 93 instances — impact: brand consistency; LOW effort, wide diff
Counts: index 26, faq 47, privacy 20. Includes `<title>`, meta description, OG/Twitter descriptions, JSON-LD answer text. **Blocked on Decision 3 (confirm rule).**

### F11. No content/topical-authority surface — MED SEO impact, MED effort
No `/field-notes` or journal section; nothing for the mesh-networking community to link to. Phase 5 scaffolding (3 cornerstone stubs) + sitemap entries.

### F12. Stale CLAUDE.md contradicts the live site — process risk, LOW effort
CLAUDE.md still describes a single-page iOS-app site, forbids naming Meshtastic, and references a `.features-grid` template that has changed. Any future Claude session will follow wrong instructions. Recommend updating it this pass (kept: the Meshtastic prohibition unless you say otherwise — see Decision 5).

## P2 — Performance (homepage only; other pages are 100)

### F13. Homepage Perf 58: LCP 3.1 s, TBT 2,330 ms — HIGH effort-to-fix fully, MED conversion impact
Drivers: ~5.2 s main-thread scripting (three.js hero: 255 KB module, shader compile, per-frame raymarch) + render-blocking Google Fonts CSS. CLS already 0. CI has perf assertions disabled, so this regresses silently.
**Fix options (Phase 6):** defer three.js import until after LCP/idle + `requestIdleCallback`, cap DPR, pause off-screen; inline critical font CSS or self-host with `font-display: swap`; re-enable a perf budget in CI at a realistic threshold. Budget target LCP < 2.5 s is achievable; Perf ≥ 95 with the WebGL hero kept is **not guaranteed** — tradeoff to surface if hit.

## P3 — Minor / hygiene
- F14. Privacy page `<nav>` lacks `aria-label` (a11y score unaffected; consistency nit).
- F15. Modal has no focus trap (Tab escapes the open dialog). WCAG 2.2 AA nicety; Lighthouse doesn't catch it.
- F16. `.env.example` references stale behavior ("replace the console.log in index.html") — Buttondown is already wired. Update or prune.
- F17. `concept-preview.html` untracked in repo root — delete or move to a scratch dir to avoid accidental commit.
- F18. FAQ hero copy "Everything you need to know before you head past the last cell tower" duplicates homepage H2 phrasing ("Past the Last Cell Tower") — fine, but watch for keyword cannibalization when field-notes pages land.

## Explicitly verified non-issues
- robots.txt + sitemap.xml present, cross-referenced; no `noindex`; canonicals + unique titles/descriptions + OG/Twitter on all pages; html-validate clean; no secrets in repo; no Meshtastic mentions; life-safety disclaimer intact in 3 places; skip links present; `prefers-reduced-motion` respected by all animation paths (reveal, counters, particles, WebGL bail-out); waitlist success/error states implemented with double-opt-in copy.
