# Performance baseline — Plan 2, Phase 0

Recorded 24 Dec 2026 from the working tree (no live store / no Lighthouse
run available in this environment). This is the static ceiling, not a
measured page score. **Do not optimize against this alone** — re-measure
with Lighthouse (mobile + desktop) on an unpublished draft before
changing `global.js` or the cart MutationObserver.

## Budgets

| Metric | Budget | Pages |
|---|---|---|
| LCP | ≤ 2.5 s | Home, coffee product, collection, cart drawer |
| CLS | ≤ 0.1 | Same |
| INP | ≤ 200 ms | Same (mid-tier Moto-class device) |

## Static payload ceiling (all files in `assets/`)

| Asset set | Files | Total |
|---|---|---|
| JavaScript | 34 | 215.1 KB |
| CSS | 70 | 380.9 KB |

Per-page loads are a subset (layout loads `base.css` + a small deferred
set; `product-coffee.css`/`.js` only on the coffee product template;
`cart-enhancements.*` only when `cart_type == 'drawer'`, CSS behind the
print-media swap). Measure per-template payload in the draft, not from
these totals.

## Already in place (verified 24 Dec 2026)

- All layout scripts use `defer="defer"`; `cart-enhancements.css` uses
  the print-media swap (layout/theme.liquid, cart-drawer block).
- Coffee gallery: first image `loading="eager"` +
  `fetchpriority="high"`, rest lazy, responsive `srcset` to 1600w.
- `image-banner` sets `fetchpriority="high"` for the first section
  only — the homepage hero is the LCP element; keep it that way.
- Cart recommendations fetch is gated on cart-product-set changes.

## Decisions

- **F8 corrected:** `assets/sparkle.gif` (175.1 KB) is *not* orphaned —
  `assets/base.css` defines `--sparkle: url('./sparkle.gif')` (Dawn's
  hover easter egg). It is only downloaded when that animation runs.
  Do not delete it; removing it breaks a Dawn variable. Revisit only
  with an upstream Dawn change.
- **Do not gate `global.js` (42.8 KB)** behind template checks without
  an INP trace showing it matters: Dawn registers components in it on
  every page, and a wrong gate breaks pages silently.
- **Do not touch the cart MutationObserver** until a drawer-open trace
  shows it in INP; it is debounced and self-filtering by design.

## Next measurement step

`shopify theme dev` / `shopify theme push --unpublished`, then run
Lighthouse on Home, one coffee product (all metafields), a collection
with sidebar filters, and the cart drawer. Record scores here, in a
table, before any Phase 2 diet work.