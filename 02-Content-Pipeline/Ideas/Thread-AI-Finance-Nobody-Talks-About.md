---
status: idea
platform: x-twitter
content-type: thread
priority: high
tags:
  - status/idea
  - eden/cta
  - eden/technical
  - platform/x
source-feature: AI-Research-Layer
created: '2026-03-08'
---
# Thread: 5 Things We Learned Building AI Agents for Finance

> A Twitter/X thread sharing real lessons from building the scanner — positions us as experienced builders.

---

## Core Insight
Building AI for finance is fundamentally different from building AI for other domains. Share hard-won lessons to establish credibility and attract custom development clients.

## Thread Outline

**Tweet 1 (Hook):**
5 things we learned building AI agents for finance that nobody talks about. 🧵

**Tweet 2:**
1/ AI should research, not decide. Our scanner uses Gemini AI to gather 10+ sourced claims per stock. But the scoring engine? Pure deterministic math. Zero AI. Because financial decisions need reproducibility.

**Tweet 3:**
2/ "Worst case" needs provenance. Anyone can type "20% downside" into a model. We pin every floor to a specific fiscal year's trough data. If you can't cite the source, it's not a floor — it's a guess.

**Tweet 4:**
3/ Non-linear risk scoring is non-negotiable. A stock with 40% downside isn't 2x riskier than 20% downside. It's ~3x. Your risk model needs to reflect that or your portfolio will learn the hard way.

**Tweet 5:**
4/ Epistemic humility > confidence. We built a 5-question filter that asks: Do we actually KNOW enough to make this bet? If not, the position gets cut — no matter how good the upside looks.

**Tweet 6:**
5/ Stage contracts save you from spaghetti. Every pipeline stage has a formal input/output schema validated by JSON Schema. Nothing flows between stages without validation. This sounds boring. It's actually the most important architectural decision we made.

**Tweet 7 (CTA):**
We built the EdenFintech Scanner with these principles. We build custom AI agents for financial firms with the same discipline.

Your process. Our engineering. → [link]

## Source Material
- [[01-Product/Features/AI-Research-Layer|AI Research Layer]]
- [[01-Product/Features/Deterministic-Valuation|Deterministic Valuation]]
- [[01-Product/Differentiators/AI-Augmented-Not-AI-Dependent|AI-Augmented Not AI-Dependent]]
- [[01-Product/Use-Cases/Custom-AI-Agents|Custom AI Agents]]
