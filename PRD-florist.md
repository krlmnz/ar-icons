# Florist
> Turn a couple's inspiration into a wedding *trip invitation* — with a custom, printable area map as the hero artifact — so their guests both "get it" and show up.

| Owner        | Karol                     |
| Status       | Draft                     |
| Version      | 0.1                       |
| Last Updated | 2026-07-21                |
| Audience     | Design + Build (self)     |

*Consolidates four strategy docs (agentic-vs-florist, trip-invitation reframe, JTBD audit, competitive/VoC scan) + the CMS brief into build-facing requirements. Supersedes nothing.*

---

## Section 0 — Alignment Map

Solo project — Karol holds all decision rights (problem scope, design direction, technical approach, launch, metrics). Decision rights are not the risk here; **scope discipline is**. The two decisions most likely to be relitigated against yourself, and the standing answer:

- **"Should I build RSVP/registry properly?"** → No. Table stakes, saturated (91% adoption), owned by Zola/Joy. RSVP-lite only.
- **"Should group payments come into v1?"** → No. Coordination job, dilutes the taste proof. v2.

---

## Section 1 — Background & Context

**1.1 Company snapshot**
Solo/pre-product. No company, no customers, no revenue yet. The asset base is a personal one: cartographic craft (Maki icons, USNPS symbols, hand-drawn map work) and a design-tokens-as-platform lens. The build target is a low-cost custom stack (Astro + Keystatic + Vercel/CF) that can host public content, docs, and gated prototypes. This PRD scopes the **first prototype**, not the business.

**1.2 The customer**
Primary persona is the **couple** planning in stolen evening hours, decision-fatigued, doing this exactly once and never building expertise. Their stated frustration is "did Aunt Linda RSVP" — but their *unspoken* #1 fear is **"will people actually come, and will they get it?"** Secondary v1 persona: the **helper** (sister/MOH) building it for the bride, whose job is "make her happy and don't break anything" — highest stakes-to-skill ratio. Planners and Etsy artists are real but out of v1 (see §5, §4 personas).

**1.3 Strategic fit**
Functional wedding-site jobs (info broadcast, RSVP, registry) are commoditized, free, and saturated. The durable, un-templatable jobs are emotional: **"feel like us"** and **"did I think of everything."** They regenerate with every cohort (~2M US weddings/yr, fully replaced annually) and get *harder* as templates proliferate — templating creates its own demand for de-templating. Florist targets exactly these. If we don't build it, the wedge (map-led taste) stays unclaimed and the space keeps splitting between templated-free (Zola/Joy) and bespoke-$2k, leaving the "distinct but not $2k" middle open.

---

## Section 2 — Problem Definition

**2.1 Problem statement**

> We have observed that **couples (and the helpers building for them)** struggle to **make a wedding site that feels like them and reassures guests enough to travel** because **the free incumbents are templated (aesthetic dilutes as adoption grows) and the bespoke alternative costs ~$2k and hand-assembles a Squarespace + plugin + Canva + map-maker stack**. This results in **sites that read as generic and under-communicate the weekend, correlated with lower guest confidence and attendance**. We believe **Florist — a taste-collaborator that leads with a custom, printable area map and offers 2–3 divergent rendered directions** will fix this by **producing a "trip invitation" that prefigures the event and keeps authorship with the couple.**

**2.2 Evidence table**

| Signal type   | Source                                | Finding                                                                 |
|---------------|---------------------------------------|-------------------------------------------------------------------------|
| Quantitative  | The Knot 2026 Real Weddings Study     | 91% of couples created a wedding website (up from 76% in 2019) — functional layer is saturated. |
| Quantitative  | Zola (public figures)                 | 2M+ couples/yr, $3B+ gift purchases facilitated — "design leader" position is the bar to beat. |
| Competitive   | Market scan (Zola, Joy, Minted, Knot) | No platform leads with "describe your wedding, AI builds it"; Minted is stationery-first with the site as a downstream surface — the map-led/event-led quadrant is unoccupied. |
| Qualitative   | VoC scan (reviews, Reddit, forums)    | Couples "on Reddit at 1 AM" comparing platforms, exhausted; recurring pulls are design flexibility (Zola) and fee transparency (Joy). |
| JTBD analysis | Ulwick opportunity scoring (internal) | "Reduce planning anxiety / feel in control" scores ~15 and "feel personal" ~12 — the highest unmet-need jobs; functional jobs score ~6–10 (low). |

**2.3 What we decided and why**

- **Ruled out: agentic "AI builds your site."** Trivially copyable, removes authorship (couples want to feel they *made* it), and ignores artifacts users already have (Pinterest, venue photos). Chosen instead: taste-collaborator — bring inspiration → get 2–3 opinionated directions → edit with guardrails.
- **Ruled out: competing on functional jobs.** Free, saturated, owned. Build the minimum RSVP-lite and stop.
- **Ruled out: open/infinite house-style generation.** It *is* the taste-dilution risk. Chosen: curated ~30–50 house styles, 6 symbols, 3 palettes, 3 directions.
- **The one autonomy we keep:** invisible theme propagation (one token → many surfaces).
- **Open questions before v1 ships** — see §7.

---

## Section 3 — Goals & Success Metrics

**North Star**

> **Event outcome, not artifact quality.** Directionally: guest attendance rate / "guests got it" vs. an industry baseline. Chosen deliberately over "site looks great" because it is harder and far more defensible — "couples using Florist see X% higher attendance" is a thesis no incumbent can tell.
>
> ⚠ Outcome is **not measurable at prototype stage** (no real events). See §3.1 for the metric the prototype is actually graded on and §7 for the instrumentation decision.

**3.1 Objective metrics**

The prototype (this doc's real deliverable, §5) is graded on *whether the model feels right*, not on event outcomes. Product-stage metrics are listed but baselined `[MISSING]` until there is traffic.

| Metric | Owner | Baseline | Target | By when |
|--------|-------|----------|--------|---------|
| **Prototype:** map-led first-run reads as natural, not backwards | Karol | — | Qualitative yes from ≥4 of 5 test users | Prototype test round |
| **Prototype:** 3 proposals read as taste, not templates | Karol | — | ≥4 of 5 users can name how two directions *disagree* | Prototype test round |
| **Prototype:** theme propagation is legible | Karol | — | Changing 1 token visibly updates ≥3 surfaces in the demo | Built into prototype |
| **Product:** activation (finish a shareable map) | Karol | `[MISSING — no traffic]` | TBD | 30d post-launch |
| **Product:** north-star attendance uplift vs. baseline | Karol | `[MISSING — needs post-event survey]` | TBD | Post first cohort |

**3.2 Guard-rails (must not regress)**

- Contrast pairs stay **WCAG AA-legible** after *any* palette/token change (hard rule of the theme engine).
- Map never renders as default "Google blue" — a styled default is the floor, even in empty state.
- No visible prompt box, no spinner-gated "generation" the user can't predict — the florist feel breaks the moment output surprises them.
- Print export stays truly print-ready (offline, welcome-bag quality) — non-negotiable.

---

## Section 4 — Jobs to Be Done

| # | Situation | Motivation | Outcome |
|---|-----------|------------|---------|
| J1 | When planning in stolen evening hours, decision-fatigued | I want a site that feels like *us* without decision fatigue | so I can feel on top of it |
| J2 | When I (helper/MOH) am building it for the bride | I want to make her happy and not break anything | so I can hand off something she loves |
| J3 | When guests are deciding whether to travel to our wedding | I want the site to prefigure the weekend (place, mood, what to do) | so I can get a confident yes, not a maybe |
| J4 | When I've picked a direction and want to make it mine | I want to edit copy, POIs, and pages without breaking the look | so I can keep authorship while the theme holds |

*Personas doing these jobs — v1 serves the two highest-volume; multi-site (v2) unlocks the other two:*

| Persona | Volume / LTV | v1? |
|---------|--------------|-----|
| **Couple** | 1 event | **v1** |
| **Helper** (sister/MOH) | 1 event · highest stakes-to-skill | **v1** |
| Planner | 20/yr → subscription | v2 |
| Etsy artist | 100/yr → platform | v2 |
| *Special case:* destination couple | 3 artifacts (save-the-date → main → gallery) in one theme | best demo of theme reuse; validates tokens-as-platform |

---

## Section 5 — Scope

**5.1 Scope boundary**

| IN SCOPE (v1) | OUT OF SCOPE (v1) | FUTURE (v2+) |
|---------------|-------------------|--------------|
| Map-led first-run | Group payments / hotel blocks (Bet 03) | Coordination layer (blocks, group pay, multilingual) |
| Inspiration ingestion (image + link) | Sophisticated RSVP (text RSVP, dietary export) | Multi-site for planners + Etsy artists |
| 3 divergent proposals, hero = map | Planner white-label dashboard | Asset export suite (save-the-dates, signage, thank-yous) |
| Theme token system + propagation | Multilingual | House-style library expansion (→30–50) |
| Custom map: 6 symbols, couple POIs, **print export** | Pattern-fills tool | Post-event gallery microsite |
| Manual editor with guardrails | | Attendance-outcome instrumentation |
| Core pages (welcome, story, schedule, travel, RSVP-lite) | | |

> **The out-of-scope column is the most important one.** RSVP-lite is table stakes, not the product — build the minimum and stop. Everything in OUT is a job we deliberately concede to incumbents or defer to keep the taste proof undiluted.

**Prototype vs. product:** v1's *first proof* is a lo-fi, single-file, clickable first-run (§5.3). What must be **real** in it: map styling, the divergence between proposals, and theme propagation shown in miniature. What is **faked** (fine for lo-fi): real generation, real backend, real auth.

**5.2 Feature specifications**

---
**FEATURE: Map Guide** — *the wedge; the reason someone chooses Florist and the single hardest thing to copy (needs cartographic taste, not an API call).*

**User stories**
- As a couple, I want a styled area map matched to our theme so that our location leads the story, not a generic pin.
- As a couple, I want to pin and label the places we love (ceremony, coffee spot, the hike) so that guests experience the weekend we planned.
- As a couple, I want a print-ready map so that it lives in the welcome bag and the hotel concierge desk.

**Acceptance criteria**
- ✓ Given a venue address, when the map renders, then it is styled to the active theme (never default Google blue).
- ✓ Given the 6-symbol set (lodging, dining, ceremony, transit, viewpoint, activity), when the couple pins a POI, then they can place + label it and it inherits theme fills.
- ✓ Given a finished map, when the couple exports, then they get a print-ready artifact (welcome-bag / concierge handout quality, offline).

**Edge cases & error states**
- ⚠ Empty state: venue-only map with a prompt to add the first POI (still fully styled).
- ⚠ Error state: address not found → fall back to manual pin-drop on the styled map, no dead end.
- ⚠ Loading state: styled base map paints first; POIs/labels hydrate without a blocking spinner.

**Design constraints**
- Symbols are a **finite curated set of 6** — not a free icon library. Curation is the value.
- Map style is part of the theme system — a Chilean coastal wedding ≠ a Hudson Valley wedding.

---
**FEATURE: Proposal Engine** — *surfaces 3 rendered directions from inspiration; proposals that agree are a design failure.*

**User stories**
- As a couple, I want 2–3 opinionated directions from my inspiration so that I choose, not start from a blank page.
- As a couple, I want each direction rendered *as its map* with a one-line rationale so that I read taste, not a template menu.

**Acceptance criteria**
- ✓ Given ingested inspiration, when proposals return, then there are exactly 3 directions (2 anchored to named traditions + 1 wildcard), each with a one-line rationale.
- ✓ Given the 3 directions, when compared, then they are **measurably divergent** — palette, type, map style, and tone all differ.
- ✓ Given the hero of each proposal, when shown, then it is the map (not a full-site mockup).

**Edge cases & error states**
- ⚠ Fallback (thin inspiration): offer 3 house styles "by feel" rather than a blank state.
- ⚠ No visible prompt box or generation spinner — proposals appear as reactions, not as an AI performing.

**Design constraints**
- Recommendation rendering is **hybrid**: initial proposal fully rendered (map hero); refinement is modular (palette/type/map-style as separable components).

---
**FEATURE: Theme System** — *the invisible engine; the reason multi-site/multi-persona works later and the engineering core.*

**User stories**
- As a couple, I want changing one color to update everything so that I never hand-edit the map, headers, dividers, icons, and exports.
- As a couple, I want new pages to inherit the look so that the site stays coherent as it grows.

**Acceptance criteria**
- ✓ Given a change to a primary token, when applied, then it propagates to map fills, headers, dividers, icons, and exports.
- ✓ Given a new page is added, when it renders, then it inherits the type + spacing system automatically.
- ✓ Given any palette change, when applied, then contrast pairs remain AA-legible (auto-adjust or reject).

**Design constraints**
- Tokens as `:root` CSS custom properties (Fraunces display / Manrope body per CMS brief).

---
**FEATURE: Editor (guardrailed)** — *opinionated, not locked.*

**User stories**
- As a couple, I want to edit copy, layout, photos, POIs, and page structure so that the site is authored by us — while the theme holds throughout.

**Acceptance criteria**
- ✓ Given any edit (copy/layout/photo/POI/page), when made, then the theme constraints still hold.
- ✓ Given an edit, when made, then it previews instantly — nothing generates behind an unpredictable spinner.

**Edge cases & error states**
- ⚠ Empty state: placeholder copy reflects the *event*, not "Welcome to our wedding" (e.g. "Welcome to a weekend in the Casablanca Valley").

---
**FEATURE: Core pages + RSVP-lite** — *table stakes; build the minimum and stop.*

**Acceptance criteria**
- ✓ Given the chosen theme, when the hub opens, then it shows "What's on this site" — welcome, story, schedule, travel, RSVP-lite — each inheriting the theme.
- ✓ RSVP-lite captures attendance yes/no only. No text RSVP, no dietary export, no plus-one logic in v1.

**Design constraint**
- The hub is home base, **not** a template gallery.

**5.3 Core workflow** — the 5-beat prototype first-run

| Step | User action | System response | Design requirement |
|------|-------------|-----------------|-------------------|
| 1 · Location | Drops the venue / area | Area rendered in a default *styled* map | Location leads. No "tell us about your wedding." Never Google blue. |
| 2 · Inspiration | Uploads 1–3 images or pastes a link | "We noticed these colors + this mood — start here?" | AI is invisible. No prompt box, no visible generation. |
| 3 · Proposals | Reacts to 3 directions, each rendered *as its map* | 3 named, divergent styles (+1 wildcard) each with a one-line rationale | Hero artifact = map. Proposals must visibly disagree. |
| 4 · Edit loop | "Warmer." "Lose the eucalyptus icon." "Add the coffee spot." | Instant preview; theme ripples across surfaces | Fast back-and-forth. Never a surprise output. |
| 5 · Hub | Opens "What's on this site" | Pages inheriting the chosen theme | Hub is home base, not a gallery. |

---

## Section 6 — Technical Requirements

| Constraint | Value / Requirement |
|------------|---------------------|
| Tech stack | Astro (static-first, custom design) + Keystatic (git CMS, `/admin`) + Vercel or Cloudflare Pages (free tier). Pagefind for docs search. |
| Prototype form | Lo-fi single-file clickable first-run. Generation/backend/auth faked; map styling, proposal divergence, theme propagation real. |
| Map rendering | Styled vector map (Mapbox or equivalent). **Map style is a theme output**, not a fixed basemap. Print export must be real. |
| Design tokens | CSS custom properties on `:root`. Fraunces (display), Manrope (body), Instrument Sans (alt). Dark theme default per CMS brief. |
| Accessibility | Contrast pairs must stay **WCAG AA** after any token change — enforced by the theme engine, not left to authors. |
| Authentication | **Deferred** — wire Clerk only when the first gated prototype needs a login wall. Not in the map/proposal proof. |
| Performance | Fully-rendered HTML (Astro default). Instant edit→preview; no blocking spinner on generation. |
| Security | **Mapbox token exposure is a launch blocker**, not a fork. Client-exposed tokens leak — resolve (proxy / URL-restricted token / server-side render) before any *public/shareable* prototype. |
| Data / privacy | N/A at prototype (no real auth/PII). Revisit when RSVP-lite persists guest data. |

**Related documents** (link, don't duplicate)
- [ ] Design tokens / house-style library spec — `[MISSING — Karol to create]`
- [ ] Symbol set spec (6 symbols, drawn) — `[MISSING — Karol to create]`
- [ ] CMS brief — exists (Astro + Keystatic + Pagefind); reference, don't absorb.
- [ ] Mapbox token strategy note — `[MISSING — blocks shareable prototype]`

---

## Section 7 — Risks & Open Questions

| Risk / Assumption / Dependency | Likelihood | Impact | Mitigation | Owner |
|-------------------------------|------------|--------|------------|-------|
| Mapbox token leaks (client-exposed) | High | High | Proxy / URL-restricted token / server-side render before any public prototype | Karol (Eng) |
| **Taste dilution at scale** — sites start looking alike, "feel like us" collapses | Medium | High | Curated constraints: 6 symbols, 3 palettes, 3 directions, ~30–50 house styles; a taste interview that pulls couple-specific signal | Karol (Design) |
| Proposals don't visibly disagree → read as templates | Medium | High | Enforce divergence across palette+type+map-style+tone as an acceptance gate | Karol (Design) |
| No qualitative user signal yet — problem evidence is market-level, not couple-level | High | Medium | One round of 5 interviews to harden §2 before real PRD | Karol |
| North-star (attendance) unmeasurable pre-event | High | Medium | Instrument post-event survey from day one *if* outcome is the chosen metric | Karol |
| Solo scope creep into functional jobs (RSVP/registry) | Medium | Medium | Standing "OUT column" rule (§0); RSVP-lite = attendance only | Karol |

**Open questions** (must be resolved before v1 ships)

| Question | Owner | Due |
|----------|-------|-----|
| Mapbox token strategy — which mitigation? | Karol | Before any shareable prototype (blocker) |
| North-star: event outcome vs. artifact quality — changes what we instrument from day one | Karol | Before build |
| Group payments (Bet 03) — in or out of v1, so scope stops moving | Karol | Before build (lean: **out / v2**) |
| Qualitative signal — run 5 couple interviews to harden §2 | Karol | Before writing the real (non-draft) PRD |
| Business model — price the *artifact* (couples) vs. subscription (planners, later)? | Karol | Before pricing tests (lean: price the artifact) |

---

## Section 8 — Post-Launch Review (stub)

*Fill after launch. Do not populate before.*

| Question | Target | Actual |
|----------|--------|--------|
| Did we solve the problem? | §2 evidence (generic/under-communicated sites) eliminated | [Post-launch] |
| Did we hit our north star? | [Target once §7 north-star decided] | [Actual] |
| What changed for users? | Measurable behavior change (attendance / "got it") | [Evidence] |
| Top 3 learnings | — | [Learnings + actions] |

---

## What's needed to finalize this draft

- **Mapbox token strategy** — a real blocker; nothing is shareable until it's resolved. Pick a mitigation (proxy / restricted token / server render) and write the one-page note referenced in §6.
- **North-star decision (outcome vs. quality)** — this changes what you instrument on day one. It's the difference between shipping a post-event survey now or never. Lean is outcome; confirm it.
- **Group-payments call** — mark it in or out so scope stops moving. Lean is out/v2; make it official.
- **5 couple interviews** — §2's evidence is entirely market-level. One round hardens the problem from "the market says" to "couples say," which is what a real (non-draft) PRD needs.
- **Two missing spec docs** — the house-style library (~30–50) and the 6-symbol set. These are the anti-dilution moat; without them the divergence and curation acceptance criteria can't be verified.
