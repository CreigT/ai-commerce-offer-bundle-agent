# OPERATIONAL CARD — Offer & Bundle Agent (Day 11)
**Sponsored by CREIGNIFICENT LLC** · Autonomous AI Commerce (CREIGNIFICENT AI OS)

## Purpose
Consume Day 10 Scheduler outputs (`scheduler-output.json`, specifically `forPhase2` / `gateDecision`) and Day 4 Pricing Agent outputs (`pricing-output.json`) — or manual SKU inputs — to design high-margin product bundles, build a 3-step upsell ladder (Order Bump, Post-Purchase Upsell, Downsell), validate non-stackable discount/promo rules against discount floors and margin minimums, save draft packages locally, and export `offer-bundle-output.json` (with `forAdCampaign` handoff for Day 12 Ad Campaign Agent).

## Trust boundaries
- **100% client-side, offline-first:** Runs entirely in the browser with zero backend, zero network calls (`connect-src 'none'`), zero API keys, and zero external fonts/CDNs.
- **Untrusted input handling:** All pasted/uploaded JSON and typed strings are rendered solely via `document.createElement` and `textContent` (zero `innerHTML`, `outerHTML`, `eval`, or `new Function`). JSON paste/upload inputs are capped at 500 KB; numeric fields reject `NaN`, `Infinity`, and out-of-range values; CSV exports neutralize spreadsheet formula prefixes (`=`, `+`, `-`, `@`, tab, CR).
- **Local persistence only:** Saved draft packages live only in browser `localStorage` (`aic-offer-bundle-agent-v1`, capped at 20 entries) and in files explicitly downloaded by the operator.

## Enforcement
- **Human-in-the-loop draft gate:** Labeled `DRAFT / OFFER PLANNER — human approval required; never auto-publishes`. Cannot write to Stripe, Shopify, or storefront price tables.
- **Upstream Day 10 gate propagation:** When Day 10 `forPhase2.gateStatus` is `HOLD_SCALING`, the module flags all offers as `DRAFTING ONLY (DO NOT LAUNCH PROMOTIONS)` and propagates `scalingAllowed: false` to Day 12.
- **Deterministic margin & floor guardrails:** Every bundle and upsell step is evaluated in integer cents against (1) combined Day 4 `discountFloor`, (2) `CONFIG.guardrails.minBundleMarginPct` (default `35%`), and (3) `CONFIG.guardrails.maxBundleDiscountPct` (default `35%`). Promo codes are checked against `CONFIG.guardrails.maxPromoDiscountPct` (default `25%`) and default to `stackable: false`. Any violation sets verdict `BLOCKED`.

## Non-goals
- Not a live checkout engine, coupon generator API, or automatic storefront updater.
- Does not send customer emails, launch paid ads, or process payments.
- Does not replace legal/tax compliance review for promotional claims.

## Verification
- Static audit: zero forbidden sinks (`innerHTML`, `outerHTML`, `document.write`, `eval`, `new Function`, `fetch`, `XMLHttpRequest`, `WebSocket`), single `CONFIG` object at top of `<script>`, visible CREIGNIFICENT LLC sponsor text, OG/Twitter tags + 1200×630 `og-card.png`, on-page Data Card.
- Headless Chrome / Playwright verification: 0 console errors, 0 page errors, 0 external network requests, `HOLD_SCALING` gate detection, `BLOCKED` verdict on excessive discount, XSS payload inert in Campaign Label / Bundle Name / Promo Code, and 0 px horizontal overflow at `375×812` mobile viewport.

## Next step
**Day 12 — Ad Campaign Agent (Phase 2 — Revenue)** (`ai-commerce-ad-campaign-agent`): consume `forAdCampaign` from Day 11 (`offer-bundle-output.json`) to draft multi-channel ad copy variants, audience hooks, and strict budget caps (drafts only, respecting upstream scaling gates).
