---
tags:
  - eden/assets
  - eden/templates
created: '2026-03-08'
---
# Content Templates

> Reusable templates for creating content across platforms.

---

## LinkedIn Post Template

```markdown
---
status: draft
platform: linkedin
content-type: [thought-leadership/feature/case-study/insight]
target-audience: [hedge-funds/investors/advisors/prospects]
tags:
  - eden/[type]
  - platform/linkedin
target-date: YYYY-MM-DD
---

# [Title]

## Hook (first 2 lines — must compel "see more" click)
[Contrarian statement or surprising insight]

## Body (800-1500 chars)
[Value delivery — insight, methodology explanation, or story]

## CTA
[From [[04-Assets/CTA-Library|CTA Library]]]

## Hashtags
[From [[04-Assets/Hashtag-Strategy|Hashtag Strategy]]]
```

---

## X / Twitter Thread Template

```markdown
---
status: draft
platform: x-twitter
content-type: thread
target-audience: [audience]
tags:
  - eden/[type]
  - platform/x
target-date: YYYY-MM-DD
thread-length: [5-8]
---

# [Thread Title]

## Tweet 1 (Hook)
[Sharp opening + "🧵" indicator]

## Tweet 2-N (Value)
[One key point per tweet, each standalone-worthy]

## Final Tweet (CTA)
[From [[04-Assets/CTA-Library|CTA Library]]]
```

---

## Website Blog Post Template

```markdown
---
status: draft
platform: website
content-type: [blog/landing-page/explainer]
target-audience: [audience]
tags:
  - eden/[type]
  - platform/website
target-date: YYYY-MM-DD
seo-keywords: []
---

# [Title]

## Meta Description (155 chars)
[SEO-optimised summary]

## Introduction
[Problem statement — what pain does this address?]

## Body Sections
[H2 sections with clear structure]

## CTA Section
[From [[04-Assets/CTA-Library|CTA Library]]]

## Internal Links
[Links to related features/use cases]
```

---

## Content Idea Note Template

```markdown
---
status: idea
platform: [website/linkedin/x-twitter/all]
content-type: [type]
priority: [high/medium/low]
tags:
  - status/idea
  - eden/[type]
source-feature: [[01-Product/Features/[feature]]]
---

# [Idea Title]

## Core Insight
[One sentence — what's the key message?]

## Why It Matters
[Why should the audience care?]

## Angle
[How will we present this?]

## Source Material
[Links to product notes, features, differentiators]
```

---

[[04-Assets/Brand-Voice|Brand Voice]] | [[00-Dashboard|← Dashboard]]
