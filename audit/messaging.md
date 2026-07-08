# Messaging & Merchandising Architecture
Date: 2026-07-08 · Inputs: `audit/findings.md` + owner decisions (em dashes out, kit pricing set, email-only, iOS & Android at launch, no Meshtastic, photo placeholders)

## 1. Above-the-fold value prop — pressure-tested, KEEP with one change

**H1: "Your Group. Always Connected."** — keep. It names the buyer's actual fear (losing the group), not the technology. Passes the em-dash rule already.

**Sub: "Encrypted mesh communication for the backcountry. No cell towers. No cloud. No compromises."** — keep structure, one weakness: "mesh communication" is category jargon a hiker doesn't search or feel. Recommended revision (Phase 2): "See your whole group on a live map and message them with zero cell service. No cloud. No subscription. No monthly fees." Leads with the two concrete payoffs (map + messaging), keeps the negation cadence, and picks up "no cell service" (the highest-intent search phrase) above the fold.

**Hero badge:** "Coming soon to iOS & Android" — now correct per decision 4. Keep.

**Primary CTA:** "Get Notified at Launch" — keep. Honest, zero-friction, matches email-only decision.

## 2. Page order (new sections marked ●)

1. **Hero** — value prop + primary CTA + "See How It Works"
2. **Proof bar** — audience strip (keep)
3. **Stats strip** — keep
4. **Features** — keep, safety note stays at section end
5. **How It Works** — keep 4 steps; ● add **two-device explainer** as a visually distinct callout directly under the steps: "Radios talk to radios. One device is a paperweight; two is a conversation; four is a network that routes around ridges. Every device you add extends everyone's range." CTA-adjacent link to kits.
6. ● **"A Year of Building"** — founder section (Gap 1). Two beats:
   - **The story** (short, first person, terse): built by one person over a year because existing options meant sourcing boards and flashing firmware; built for his own group first.
   - **The field test** (the credibility engine): honest conditional numbers in the site's telemetry/topo idiom. Ranges rendered as a spec readout, not marketing claims: "P2P 1.5–2 MI · W/ RELAY 3.5–4+ MI · TERRAIN + LINE-OF-SIGHT DEPENDENT · TESTED: SOCAL CHAPARRAL." Photo slots ship as **clearly-styled placeholders** (unbranded sample-device photos withheld by decision 6; no fakes).
   - ● Repeat primary CTA at end of this section ("proof → ask" adjacency).
7. **Devices** — restructured kit-first (see §3). ● Section-level CTA.
8. **Use Cases** — keep (watch SAR card wording stays mountaineering-competent).
9. **Final CTA** — keep; fix secondary button destination (F5) to the restructured Devices section, relabeled "See the Devices".
10. ● **Sticky mobile CTA bar** — appears after the user scrolls past the hero CTA, dismissible, safe-area aware.

Rationale for founder-before-devices: the vaporware objection must die *before* the price ask. Field-tested numbers directly above the SKU grid converts the section from "render of a product" to "product that exists."

## 3. Merchandising: kit-first value ladder (Gap 3)

**Card order and framing (2 kits leading, 2 singles as add-ons):**

| Position | SKU | Price | Frame |
|---|---|---|---|
| 1 (lead, largest) | **Group Kit** — 2 Tags | **$189** | "The minimum viable group. Two Tags, pre-paired, ready at the trailhead." |
| 2 (lead) | **Trail Leader Package** — 3 Tags + 1 Pocket | **$360** | "One leader with a screen and longer range; three on the map. Save $136 vs buying separately." |
| 3 (add-on row) | Smoke Signal Tag | $99 | "Add one to your group." |
| 4 (add-on row) | Smoke Signal Pocket | $199 | "Upgrade a group member to a screen." |

- Savings math (derived, printed only on Trail Leader): 3×$99 + $199 = $496 → $360 saves $136 (27%). The 2-Tag kit saves only $9 vs 2 singles, so **no savings claim on it**; its value frame is "pre-paired, one box, ready to hand out," not discount.
- Section headline stays "No Monthly Fees. Ever." (strongest claim, keep) with intro rewritten to include the two-device rule echo: "Devices talk to devices, so start with a kit."
- Every card keeps COMING SOON honesty; card CTA = waitlist ("Reserve your spot" opens the same modal — no payment implication).
- Schema: `Product` + `Offer` (`price`, `priceCurrency: USD`, `availability: https://schema.org/PreOrder`) for all four SKUs.

## 4. Objection map → on-page answer location

| Objection | Answered where | Status |
|---|---|---|
| Is this vaporware? | ● Founder section (§2.6); honest COMING SOON labels; waitlist-not-checkout framing | NEW |
| Does it really work? What's the real range? | ● Field-test readout with conditional miles; FAQ range answer updated to match (currently says "a kilometre or two" — unify to miles + field numbers) | NEW + EDIT |
| Do I need two devices? | ● How It Works callout; Devices intro; FAQ (exists) | NEW + KEEP |
| Which one do I buy? | Kit-first ladder (§3) | NEW |
| Is it legal? Do I need a license? | ● New FAQ entry (license-free band in the US, no ham license; nuance, no legal overclaim); Phase 5 cornerstone post | NEW |
| Is my data safe? | Features "Your Data, Your Device"; FAQ privacy cluster; privacy page | KEEP |
| Is this a rescue device? | Life-safety disclaimer ×2 on home + FAQ + schema descriptions | KEEP, do not weaken |
| Why not a satellite messenger? | FAQ comparison answer; Devices intro (fee contrast) | KEEP |
| iOS or Android? | Hero badge, footer spec, FAQ availability answer — all unified to "iOS & Android at launch" | EDIT (F7) |
| Monthly fees later? | Devices headline + FAQ "will there ever be a subscription" answer | KEEP |

## 5. Voice guardrails for the new copy
- Terse, outdoors-literate, first-person-singular allowed once (founder section only).
- Range claims always conditional; keep FAQ's "treat any fixed number with suspicion, including ours" — it's the most credible sentence on the site.
- SAR material: coordination language ("cleared zones," "one live map"), never tactical cosplay.
- Zero em dashes anywhere, including meta/OG/JSON-LD.
- No Meshtastic mention (legal constraint, per owner + CLAUDE.md).

## 6. Open items for Phase 2
- Founder byline: display name for the section ("Cameron"? full name? "the founder"?) — need owner input.
- Footer spec block Android row: need a real minimum Android version (won't invent one; placeholder "Android (min version TBD)" until provided).
- FAQ device-count answer says kits are "a 2-pack or 4-pack" — becomes "a 2-Tag Group Kit or the Trail Leader Package (3 Tags + 1 Pocket)."
