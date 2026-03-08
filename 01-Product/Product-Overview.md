---
tags:
  - eden/product
  - MOC
aliases:
  - Scanner Overview
  - EFS Overview
created: '2026-03-08'
---
# EdenFintech Scanner — Product Overview

> Institutional-grade deterministic stock screening and valuation pipeline that automates deep value turnaround investing.

---

## What It Does

The EdenFintech Scanner transforms raw financial and qualitative data into **investment-ready research reports** with transparent scoring, risk assessment, and position sizing recommendations.

It solves five critical problems:
1. **Information Overload** — Reduces thousands of stocks to a focused watchlist of high-conviction opportunities
2. **Methodology Inconsistency** — Eliminates human bias with a deterministic, repeatable playbook
3. **Research Inefficiency** — Automates data gathering via Financial Modeling Prep + AI-powered Gemini research
4. **Valuation Rigour** — Mechanical downside anchoring prevents over-optimistic price targets
5. **Risk Management** — Non-linear downside scoring + confidence-adjusted position sizing

---

## How It Works

```
Raw Tickers
    ↓
[FMP + Gemini Data Fetches] → Raw Bundle
    ↓
[Structured Analysis Template] → Human Research Layer
    ↓
[Build Scan Input] → Validated JSON
    ↓
[5-Stage Deterministic Pipeline]:
    Stage 1: Screening (broken chart + 5 quantitative checks)
    Stage 2: Cluster Analysis (qualitative deep dive)
    Stage 3: Deep Analysis (valuation, CAGR, downside)
    Stage 4: Epistemic Review (5-Q confidence filtering)
    Stage 5: Report Assembly (ranking, sizing, clustering)
    ↓
JSON Report + Markdown Report + Execution Log
```

---

## Key Outputs

| Output | Format | Purpose |
|--------|--------|---------|
| Ranked Candidates | JSON + Markdown | Scored, sized, complete analysis |
| Rejected Analysis | JSON | Full breakdown of why stocks failed |
| Execution Log | Text | Complete audit trail |
| Judge Review | Optional | Advisory validation layer |

---

## Technology Stack

- **Language:** Python 3.11+
- **Data:** Financial Modeling Prep API, Google Gemini API
- **Validation:** JSON Schema at every pipeline stage
- **Output:** JSON-first architecture + Markdown reports
- **CI/CD:** GitHub Actions (unit tests, regression, asset validation)
- **CLI:** 30+ commands for granular workflow control

---

## Related
- [[01-Product/Features/00-Feature-Index|Features]]
- [[01-Product/Use-Cases/00-Use-Case-Index|Use Cases]]
- [[01-Product/Differentiators/00-Differentiator-Index|Differentiators]]
- [[00-Dashboard|← Dashboard]]
