# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Obsidian content vault** for the EdenFintech Scanner — a marketing content pipeline that transforms product knowledge into publishable content for Website, LinkedIn, and X/Twitter. The primary business goal is attracting financial sector clients for custom AI agent development.

The vault lives at `/home/laudes/zoot/EdenFinTechContent` and is managed via the Obsidian MCP server (connected to a different vault — use filesystem tools or copy after MCP writes).

## Vault Architecture

```
00-Dashboard.md          ← Central hub, Dataview queries for pipeline status
01-Product/              ← Source of truth — features, use cases, differentiators
02-Content-Pipeline/     ← Content in stages: Ideas/ → Drafts/ → Ready/
03-Published/            ← Final content, organized by platform (Website/LinkedIn/X-Twitter)
04-Assets/               ← Reusable: Brand-Voice, CTA-Library, Hashtag-Strategy, Content-Templates
05-Research/             ← Target-Audience, Competitor-Landscape, Industry-Trends
```

## Content Workflow

Content moves through folders: `Ideas/` → `Drafts/` → `Ready/` → `Published/[Platform]/`. At each stage update the frontmatter `status` field and corresponding `#status/*` tag. See `02-Content-Pipeline/Content-Workflow.md` for full process.

## Conventions

### Naming
- Company name is **EdenFintech** (one word, camelCase) — never "Eden Fintech"
- Product is **EdenFintech Scanner**

### Frontmatter (required on all notes)
- `tags`: array using hierarchical tags (`eden/feature`, `platform/linkedin`, `status/idea`)
- `created`: date string
- Content notes also need: `status`, `platform`, `content-type`, `priority`
- Published notes add: `published-date`, `performance`

### Tags
- `eden/*` — content type (feature, insight, case-study, thought-leadership, technical, cta)
- `platform/*` — target platform (website, linkedin, x)
- `status/*` — pipeline stage (idea, draft, ready, published)
- `MOC` — Map of Content index notes

### Linking
- Use Obsidian wikilinks with display text: `[[01-Product/Features/00-Feature-Index|Feature Index]]`
- All paths are relative to vault root (no `EdenFintech/` prefix)
- Every note should link back to its parent index and the Dashboard
- Content ideas must link to their source product notes (`source-feature` in frontmatter)

### Brand Voice
- Confident, technical but accessible, direct, contrarian edge
- Use EdenFintech terminology (deterministic pipeline, mechanical downside anchoring, epistemic confidence) — not marketing buzzwords
- See `04-Assets/Brand-Voice.md` for full guide

### Content Creation
- Use templates from `04-Assets/Content-Templates.md`
- Pull CTAs from `04-Assets/CTA-Library.md`
- Pull hashtags from `04-Assets/Hashtag-Strategy.md`
- Every content piece should link back to source product knowledge in `01-Product/`
