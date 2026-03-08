---
tags:
  - eden/product
  - eden/feature
  - eden/technical
content-angles:
  - explainer
  - comparison
  - data-visual
created: '2026-03-08'
---
# Deterministic Valuation Engine

> Mechanical, transparent price target calculation with hard-anchored downside floors.

---

## The Formula

```
Price Target = (Revenue × FCF Margin × FCF Multiple) / Shares Outstanding
```

### Base Case
- Uses optimistic but plausible assumptions
- Revenue growth, margin expansion, multiple re-rating

### Worst Case (Mechanical Downside Anchoring)
- Every floor input traced to **specific fiscal years**
- Pinned to **5-year historical trough values**
- Not guesswork — auditable provenance for every number

### The Asymmetric Pessimism Rule
> Downward adjustments are free. Upward adjustments trigger "Heroic Optimism" flags.

This means the system is **structurally biased toward conservatism**. You can always make a bear case more bearish. Making it more bullish requires justification.

---

## Content Hooks

> **For LinkedIn:** "Every analyst has a price target. Few can tell you exactly which fiscal year their worst-case scenario is anchored to. Ours can — for every single input."

> **For X:** "Your analyst's 'worst case' = vibes. Our worst case = mechanically anchored to 5-year historical troughs with full provenance. Different game."

> **For Website:** "Transparent valuation with auditable assumptions. Every number has a source. Every floor has a fiscal year."

---

## Key Stats for Content
- Trough-Path tables trace every floor input to specific fiscal years
- CAGR calculated over 2-4 year horizons
- "Heroic Optimism" flags prevent over-bullish estimates

---

[[01-Product/Features/Multi-Stage-Screening|← Screening Pipeline]] | [[01-Product/Features/Non-Linear-Risk-Scoring|Next: Risk Scoring →]]
