---
tags:
  - eden/product
  - eden/feature
  - eden/thought-leadership
content-angles:
  - thread
  - data-visual
  - comparison
created: '2026-03-08'
---
# Non-Linear Risk Scoring

> High-risk stocks are punished disproportionately — not linearly — preventing portfolio blow-ups.

---

## The Decision Score Formula

```
Score = (100 - adjusted_downside) × 0.45 + probability × 0.40 + min(cagr, 100) × 0.15
```

### Why Non-Linear?
Moving from 20% → 30% downside carries **~1.5x the penalty** of moving from 10% → 20%. This means:
- Moderate-risk stocks: reasonable penalty
- High-risk stocks: severe penalty
- Extreme-risk stocks: near-automatic rejection

### Hard Breakpoints (Auto-Reject)
- CAGR < 30% → rejected
- Probability < 60% → rejected
- Extreme downside → rejected

### The 20% CAGR Exception
Even with a lower hurdle (20-30% CAGR), a stock can pass IF:
- CEO has elite track record
- 6+ year runway exists
- **Requires human gate** — can't auto-promote

---

## Content Hooks

> **For LinkedIn:** "In finance, risk isn't linear. A stock with 40% downside isn't twice as risky as one with 20% downside — it's far worse. Our scoring reflects this reality."

> **For X:** "Most risk models treat 20% and 40% downside as a 2x difference. Reality: it's closer to 3x. Our non-linear scoring captures what linear models miss."

> **For Website:** "Risk scoring that mirrors reality: high-risk positions are penalised disproportionately, protecting your portfolio from blow-ups."

---

[[01-Product/Features/Deterministic-Valuation|← Valuation Engine]] | [[01-Product/Features/Epistemic-Confidence|Next: Epistemic Confidence →]]
