# Mapbox Token Strategy

> Decision note. Resolves the one hard blocker in the Florist PRD (§6, §7): a client-exposed Mapbox token leaks. Nothing is publicly shareable until this is settled.

| Owner        | Karol            |
| Status       | Draft — decision needed |
| Version      | 0.1              |
| Last Updated | 2026-07-21       |
| Relates to   | PRD-florist.md §6 (Security), §7 (Open questions) |

---

## The problem, precisely

Mapbox GL and the static/raster APIs authenticate with a **public access token** that must reach the browser to render a map. Anyone can open devtools, read the token, and use it on their own site — billing your account and burning your rate limits. "Just put it in an env var" does **not** solve this: the token still ships to the client in the rendered page. This is not a Mapbox flaw; it's how any client-side map SDK works. The question is only *how much damage a leaked token can do*, and *whether it leaks at all*.

There are two separable concerns, and the right answer usually combines them:

1. **Restriction** — limit what a leaked token can do (which domains, which scopes).
2. **Isolation** — prevent the token from reaching the client in the first place.

---

## Options

### Option A — URL-restricted public token (restriction only)
Create a public token (`pk.*`) scoped to the minimum styles/APIs, and add a **URL restriction** in the Mapbox account so the token only works when the request `Referer` is one of your domains (e.g. `florist.pages.dev`, the production domain).

- **Pros:** Zero backend. Works with Mapbox GL JS as-is. Standard, Mapbox-recommended baseline. Cheapest path to a *public* prototype.
- **Cons:** `Referer` can be spoofed by a determined attacker, so it's a deterrent, not a wall. Doesn't protect against abuse from non-browser clients that forge the header. Scope reduction limits blast radius but the token is still visible.
- **Effort:** ~30 min, all in the Mapbox dashboard.

### Option B — Server-side / proxied tiles (isolation)
The secret token lives only on the server (a Cloudflare/Vercel edge function or worker). The browser requests tiles/styles from *your* endpoint; the function attaches the token and forwards to Mapbox. The token never reaches the client.

- **Pros:** Token genuinely never exposed. You can add your own rate-limiting, caching, and per-user quotas at the proxy. Fits the "Astro static + serverless when needed" stack already in the CMS brief.
- **Cons:** More moving parts. Interactive Mapbox GL JS doesn't proxy cleanly (it fetches many tile/style/font/sprite URLs directly); full isolation is easy for **static/raster** maps but awkward for a fully interactive pan-zoom map. Adds latency + a function to maintain.
- **Effort:** ~half a day for static/raster; more for full GL proxying.

### Option C — Static map images, server-rendered (isolation, simplest form)
For the prototype, most Florist surfaces don't need live pan/zoom — they need a **beautifully styled, print-ready image**. Render the map server-side (Mapbox Static Images API, or a headless render of GL) behind a function, and ship a PNG/SVG to the client. Token stays server-side by construction.

- **Pros:** Token never in the client. Matches the actual hero requirement — a *styled, printable* artifact, not an interactive slippy map. Print export (PRD non-negotiable) falls out naturally since you're already producing an image. Simplest isolation to reason about.
- **Cons:** No live interactivity (pan/zoom/hover) — POI editing needs a different affordance (e.g. edit in a form/overlay, re-render the image). Static Images API has its own rate/size limits.
- **Effort:** ~half a day.

---

## Recommendation

**Prototype now (private/internal): Option A.** URL-restricted, minimally-scoped public token. It's 30 minutes and unblocks a *private* clickable prototype today. The blast radius of a leak on an unshared demo is near zero.

**Before anything public/shareable: move to Option C** for the map artifact, keeping Option A as defence-in-depth on any residual client token.

The reasoning is that Florist's map is **a styled, printable artifact first and an interactive map second** (PRD §5.2: "print export is non-negotiable"). Option C aligns the security model with what the product actually is — server-render the styled map, ship an image, keep the token server-side, and get print export for free. Interactivity for POI placement becomes an *editor* concern (place via overlay/form → re-render) rather than a reason to expose a live token.

Full interactive GL proxying (Option B) is only worth it if user testing shows people genuinely need live pan/zoom in the guest-facing view. Defer that decision until there's signal.

---

## Decision checklist

- [ ] Create a scoped public token (`styles:read`, `fonts:read`, `datasets:read` as needed — nothing more).
- [ ] Add URL restrictions for the dev + prod domains in the Mapbox dashboard. *(Option A)*
- [ ] Confirm the prototype stays **private** (no public URL) until Option C is in place.
- [ ] Stand up a Cloudflare/Vercel function that renders the styled static map and holds the secret token. *(Option C)*
- [ ] Route the print-export path through the same server render.
- [ ] Set a billing alert / usage cap on the Mapbox account as a backstop regardless of option.
- [ ] Decide (post-testing): is live interactive pan/zoom needed? If yes, scope Option B.

---

## Open questions

| Question | Owner | Due |
|----------|-------|-----|
| Does the guest-facing map need live pan/zoom, or is a styled image enough? | Karol | After first user test |
| Mapbox vs. an alternative (MapLibre + self-hosted tiles) to avoid token economics entirely? | Karol | Before scaling past prototype |
| Where do custom map *styles* live — Mapbox Studio styles, or self-authored style JSON? Affects whether Option C can self-host. | Karol | Before house-style library build |
