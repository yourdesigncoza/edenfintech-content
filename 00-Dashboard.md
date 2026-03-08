---
tags:
  - eden/dashboard
  - MOC
aliases:
  - Eden Content Hub
  - Content Dashboard
created: '2026-03-08'
---
# EdenFintech Content Hub

> Central dashboard for the EdenFintech Scanner content workflow.
> All content flows: **Idea → Draft → Ready → Published**

---

## Content Pipeline Status

### Ideas (Backlog)
```dataview
TABLE status, platform, tags
FROM "02-Content-Pipeline/Ideas"
SORT file.ctime DESC
```

### In Progress (Drafts)
```dataview
TABLE status, platform, target-date
FROM "02-Content-Pipeline/Drafts"
SORT file.mtime DESC
```

### Ready to Publish
```dataview
TABLE platform, target-date
FROM "02-Content-Pipeline/Ready"
SORT target-date ASC
```

### Recently Published
```dataview
TABLE platform, published-date, performance
FROM "03-Published"
SORT published-date DESC
LIMIT 10
```

---

## Quick Links

### Product Knowledge
- [[01-Product/Product-Overview|Product Overview]]
- [[01-Product/Features/00-Feature-Index|Feature Index]]
- [[01-Product/Use-Cases/00-Use-Case-Index|Use Case Index]]
- [[01-Product/Differentiators/00-Differentiator-Index|Differentiator Index]]

### Content Assets
- [[04-Assets/CTA-Library|CTA Library]]
- [[04-Assets/Hashtag-Strategy|Hashtag Strategy]]
- [[04-Assets/Brand-Voice|Brand Voice Guide]]
- [[04-Assets/Content-Templates|Content Templates]]

### Research
- [[05-Research/Target-Audience|Target Audience]]
- [[05-Research/Competitor-Landscape|Competitor Landscape]]
- [[05-Research/Industry-Trends|Industry Trends]]

---

## Content Calendar
```dataview
TABLE platform, target-date, status
FROM "02-Content-Pipeline" OR "03-Published"
WHERE target-date
SORT target-date ASC
```

## Tag Index
- `#eden/feature` — Product feature content
- `#eden/insight` — Data-driven insight content
- `#eden/case-study` — Use case / case study
- `#eden/thought-leadership` — Industry thought leadership
- `#eden/technical` — Technical deep-dive
- `#eden/social-proof` — Testimonials, results
- `#eden/cta` — Call to action focused
- `#platform/website` — Website content
- `#platform/linkedin` — LinkedIn posts
- `#platform/x` — X/Twitter posts
- `#status/idea` — Idea stage
- `#status/draft` — Draft stage
- `#status/ready` — Ready to publish
- `#status/published` — Published
