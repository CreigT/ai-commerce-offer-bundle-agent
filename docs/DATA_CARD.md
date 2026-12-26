# DATA CARD — Offer & Bundle Agent (Day 11)
**Sponsored by CREIGNIFICENT LLC** · Autonomous AI Commerce (CREIGNIFICENT AI OS)

## Inputs
- **Day 10 Scheduler Output (`scheduler-output.json` or bare `forPhase2`):** reads `forPhase2.gateStatus` (`PROCEED` / `REVIEW_REQUIRED` / `HOLD_SCALING`), `scalingAllowed`, `healthScore`, `refundRatePct`, `pendingApprovals`, and `recommendedFocus`.
- **Day 4 Pricing Output (`pricing-output.json`):** array of product pricing records reading `product.name`, `product.sku`, `pricing.recommended`, `pricing.discountFloor`, `pricing.maxDiscountPct`, `pricing.marginPct`, and `inputs` (`unitCost`, `platformFeePct`, `paymentFeePct`, `fixedFee`).
- **Manual Controls:** Campaign Label, Gate Override (for planning), custom SKU entry, bundle selection & discount %, charm pricing toggle, upsell ladder steps, and promo/discount rules. Max 500 KB per JSON paste/upload.

## Outputs
- **`offer-bundle-output.json`:** `{ module, generatedAt, sponsor, draftStatus, campaignLabel, upstreamGate, guardrailSummary, bundles[], upsellLadder[], discountRules[], forAdCampaign }`.
  - `forAdCampaign`: `{ gateStatus, scalingAllowed, heroBundleName, heroBundlePrice, heroSavingsPct, approvedOfferCount, approvedPromoCodes[], recommendedFocus }` for Day 12 Ad Campaign Agent.
- **`offer-bundles.csv`:** Combined bundles, upsell ladder, and discount rules table, formula-neutralized against `=`, `+`, `-`, `@`, tab, and CR.
- **`offer-brief.md`:** Copy-ready / downloadable Markdown offer & bundle brief.

## Privacy & Retention
- No customer PII is required or collected. No data leaves the browser; zero cookies, telemetry, or external requests.
- Draft snapshots are stored only in browser `localStorage` (`aic-offer-bundle-agent-v1`, max 20 entries) and can be cleared in one click.
