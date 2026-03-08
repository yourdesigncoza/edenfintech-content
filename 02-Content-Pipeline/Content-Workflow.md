---
tags:
  - eden/workflow
  - MOC
created: '2026-03-08'
---
# Content Workflow

> How content moves through the pipeline from idea to published.

---

## Stages

### 1. Idea → `02-Content-Pipeline/Ideas/`
- Create a new note using [[04-Assets/Content-Templates|Content Templates]]
- Tag with `#status/idea` + content type + platform
- Link to source [[01-Product/Features/00-Feature-Index|features]] or [[01-Product/Differentiators/00-Differentiator-Index|differentiators]]
- Set `priority: high/medium/low` in frontmatter

### 2. Draft → `02-Content-Pipeline/Drafts/`
- Move note from Ideas → Drafts
- Update frontmatter: `status: draft`
- Update tag: `#status/draft`
- Write full content following [[04-Assets/Brand-Voice|Brand Voice Guide]]
- Add CTA from [[04-Assets/CTA-Library|CTA Library]]
- Add hashtags from [[04-Assets/Hashtag-Strategy|Hashtag Strategy]]
- Set `target-date` in frontmatter

### 3. Ready → `02-Content-Pipeline/Ready/`
- Move note from Drafts → Ready
- Update frontmatter: `status: ready`
- Update tag: `#status/ready`
- Final review for tone, accuracy, CTAs
- Confirm target publish date

### 4. Published → `03-Published/[Platform]/`
- Move note to appropriate platform folder
- Update frontmatter: `status: published`, add `published-date`
- Update tag: `#status/published`
- Add `performance` field after posting (engagement metrics)
- Add actual post URL in frontmatter

---

## Content Cadence (Suggested)

| Platform | Frequency | Type Mix |
|----------|-----------|----------|
| LinkedIn | 2-3x/week | 60% thought leadership, 30% feature, 10% CTA |
| X/Twitter | Daily | 40% one-liners, 30% threads (1/week), 30% engagement |
| Website | 2x/month | Long-form methodology + case studies |

---

## Dataview Queries

### All Ideas by Priority
```dataview
TABLE priority, platform, content-type
FROM "02-Content-Pipeline/Ideas"
SORT priority ASC
```

### Content by Platform
```dataview
TABLE status, content-type
FROM "02-Content-Pipeline" OR "03-Published"
WHERE platform = "linkedin"
SORT file.mtime DESC
```

### Published Content Performance
```dataview
TABLE published-date, platform, performance
FROM "03-Published"
SORT published-date DESC
```

---

[[00-Dashboard|← Dashboard]]
