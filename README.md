# Offer & Bundle Agent — Day 11

**Autonomous AI Commerce · Offer & Bundle Agent (Phase 2 — Revenue Begins).** Simple, static, zero-build-step, zero-secret, 100% client-side. **DRAFT / OFFER PLANNER — human approval required; never auto-publishes.**

Consume Day 10 `scheduler-output.json` (`forPhase2` / `gateDecision`) and Day 4 `pricing-output.json` via paste, file upload (500 KB cap), or 1-click **Load Sample**, or add custom SKUs manually. The agent enforces Day 10's Phase 2 scaling gate (`HOLD_SCALING` / `REVIEW_REQUIRED` / `PROCEED`), builds high-margin product bundles with integer-cent profit math, verifies every bundle and upsell step against Day 4 discount floors and minimum-margin guardrails, configures an **Order Bump → Post-Purchase Upsell → Downsell** ladder, validates non-stackable promo/discount rules, saves up to 20 draft packages locally, and exports `offer-bundle-output.json` (with `forAdCampaign` handoff for Day 12), formula-neutralized CSV, and a Markdown offer brief.

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-offer-bundle-agent/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-offer-bundle-agent

## How to use (60 seconds)
1. Open `index.html` (double-click locally, or deploy to Vercel / Netlify / GitHub Pages).
2. Review the preloaded **Sample Day 10 Scheduler + Day 4 Pricing** data, or paste/upload your own `scheduler-output.json` and `pricing-output.json`.
3. Check the **Phase 2 Gate Banner** — if Day 10 reported `HOLD_SCALING`, offers stay locked in drafting-only mode until upstream alerts are resolved (or you switch gate status after verification).
4. Pick products for a bundle, adjust discount %, toggle charm pricing (`.99`), and click **Add / Evaluate Bundle** — or load one of the 1-click bundle presets.
5. Configure the **Upsell Ladder** and **Promo / Discount Rules**, save a draft snapshot locally, and export `offer-bundle-output.json` (for Day 12 Ad Campaign Agent), CSV, or Markdown brief.

## Customize in one place
Every margin floor, discount cap, fee default, charm-pricing rule, storage cap, and sample dataset lives in a single `CONFIG` object at the top of the `<script>` in `index.html`.

## SECURE
- **Zero network / zero secrets:** Runs 100% client-side with `connect-src 'none'` in `vercel.json`. No API keys, no store credentials, no telemetry, and no external scripts or fonts.
- **XSS-safe DOM rendering:** All dynamic UI elements are created exclusively with `document.createElement` and `textContent` (zero `innerHTML`, `outerHTML`, `document.write`, `eval`, or `new Function`).
- **Input & export hygiene:** 500 KB cap on pasted/uploaded JSON, bounded numeric clamping, integer-cent currency arithmetic to eliminate floating-point drift, and CSV formula neutralization (`=`, `+`, `-`, `@`, tab, CR prefixed with `'`).
- **Human-in-the-loop guardrails:** Draft-only output; cannot publish live coupons, alter storefront prices, or bypass Day 10 `HOLD_SCALING` gates.

## VERIFY
1. Open `index.html` in a browser with DevTools open: confirm **0 console errors**, **0 page errors**, and **0 external network requests**.
2. Confirm the preloaded Day 10 sample sets the gate banner to `HOLD_SCALING` and pre-populates 2 passing bundles, a 3-step upsell ladder, and 3 non-stackable discount rules.
3. Test guardrail enforcement: create a bundle with discount `60%` (exceeds `35%` cap) and confirm its verdict is `BLOCKED`.
4. Test XSS safety: enter `<img src=x onerror=window.__xss=1>` in Campaign Label, Bundle Name, and Promo Code — verify it renders as plain text with zero script execution and zero injected `<img>` nodes.
5. Test mobile responsiveness at `375×812` viewport: verify **0 px horizontal overflow**.
6. Verify `og-card.png` is `1200×630` and matches the `og:image` meta tag.

## DOCUMENT
- [Operational Card](docs/OPERATIONAL_CARD.md) — Purpose, trust boundaries, enforcement, non-goals, verification, and next step.
- [Data Card](docs/DATA_CARD.md) — Upstream inputs (Day 10 + Day 4), output schemas (`offer-bundle-output.json`, CSV, Markdown), and privacy/retention.
- [MIT License](LICENSE) — © 2026 CREIGNIFICENT LLC.

## Autonomous AI Commerce Platform (CREIGNIFICENT AI OS)
| Day | Phase | Module | Repository |
|---|---|---|---|
| 1 | Phase 1 — Core | Storefront + Paywall | https://github.com/CreigT/ai-commerce-daily-storefront |
| 2 | Phase 1 — Core | Product Research Agent | https://github.com/CreigT/ai-commerce-product-research-agent |
| 3 | Phase 1 — Core | Product Creation / Content Agent | https://github.com/CreigT/ai-commerce-product-content-agent |
| 4 | Phase 1 — Core | Pricing Agent | https://github.com/CreigT/ai-commerce-pricing-agent |
| 5 | Phase 1 — Core | Inventory / Procurement Agent | https://github.com/CreigT/ai-commerce-inventory-agent |
| 6 | Phase 1 — Core | Sales / Order Agent | https://github.com/CreigT/ai-commerce-sales-order-agent |
| 7 | Phase 1 — Core | Customer Support Agent | https://github.com/CreigT/ai-commerce-support-agent |
| 8 | Phase 1 — Core | Refund / Reputation Agent | https://github.com/CreigT/ai-commerce-refund-reputation-agent |
| 9 | Phase 1 — Core | Analytics / KPI Agent | https://github.com/CreigT/ai-commerce-kpi-agent |
| 10 | Phase 1 — Core | Scheduler / Daily Trigger | https://github.com/CreigT/ai-commerce-scheduler |
| **11** | **Phase 2 — Revenue** | **Offer & Bundle Agent (this repo)** | **https://github.com/CreigT/ai-commerce-offer-bundle-agent** |
| 12 | Phase 2 — Revenue | Ad Campaign Agent *(next)* | `ai-commerce-ad-campaign-agent` |

---
**Sponsored by CREIGNIFICENT LLC** · Built under the CREIGNIFICENT AI OS lifecycle (`DESIGN → BUILD → SECURE → TEST → VERIFY → DOCUMENT → DEPLOY → MONITOR`).
