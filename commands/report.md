| Aspect | Details |
|--------|---------|
| **Description** | Generate a structured report — status update, weekly summary, project review, or quarterly report — from notes, data, or context |
| **Argument** | `<notes, data, or topic>` |
| **Usage** | `/docs:report` |

---

## Overview

Creates professional reports from raw inputs. Supports multiple report types: weekly status updates, project summaries, quarterly reviews, and custom reports. Extracts key data from whatever the user provides, applies the document-standards skill, and produces a polished, ready-to-share report.

## How It Works

```
User provides notes/data
        │
        ▼
┌─────────────────────┐
│ Identify report type │ ──→ weekly / project / quarterly / custom
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Extract key data     │ ──→ data-extraction skill
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Check for template   │ ──→ template-management skill
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Generate report      │ ──→ document-standards skill
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Save to file         │ ──→ file-conventions skill
└─────────────────────┘
```

## What You Can Provide

- Raw bullet points or notes from the week
- A list of completed tasks or accomplishments
- Metrics and KPIs (paste from a spreadsheet or type them)
- A Slack thread or email chain summarizing progress
- A topic and Claude will ask clarifying questions
- Nothing — just say `/docs:report weekly` and Claude will interview you

## Report Types

### Weekly Status Report
```
/docs:report weekly
```

### Project Summary
```
/docs:report project
```

### Quarterly Review
```
/docs:report quarterly
```

### Custom Report
```
/docs:report
```
Then describe what you need.

## Output Format

### Weekly Status Report

```markdown
# Weekly Status Report — [Team/Project Name]

**Week Ending:** YYYY-MM-DD
**Author:** [Name]
**Status:** Draft

---

## Summary

[2-3 sentence executive summary of the week]

## Highlights
- [Key accomplishment 1]
- [Key accomplishment 2]
- [Key accomplishment 3]

## Progress

| Task/Initiative | Status | Progress | Owner | Notes |
|----------------|--------|----------|-------|-------|
| [Task 1] | On Track | 75% | [Name] | [Brief note] |
| [Task 2] | At Risk | 40% | [Name] | [Brief note] |

## Metrics

| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| [KPI 1] | [value] | [value] | [up/down/flat] |

## Blockers & Risks
- **[Blocker]** — Impact: [description]. Mitigation: [plan].

## Next Week
- [Priority 1]
- [Priority 2]
- [Priority 3]

## Action Items

| Action | Owner | Deadline |
|--------|-------|----------|
| [Action 1] | [Name] | YYYY-MM-DD |
```

### Project Summary

```markdown
# Project Summary — [Project Name]

**Date:** YYYY-MM-DD
**Author:** [Name]
**Project Status:** [On Track / At Risk / Blocked]

---

## Executive Summary

[3-4 sentence overview of the project: what it is, current state, key decision needed]

## Objectives
1. [Objective 1]
2. [Objective 2]

## Current Status

| Workstream | Status | Completion | Lead |
|-----------|--------|------------|------|
| [Stream 1] | On Track | 80% | [Name] |

## Timeline

| Milestone | Target Date | Status |
|-----------|------------|--------|
| [Milestone 1] | YYYY-MM-DD | Complete |
| [Milestone 2] | YYYY-MM-DD | In Progress |

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk 1] | Medium | High | [Plan] |

## Budget

| Category | Budgeted | Actual | Variance |
|----------|----------|--------|----------|
| [Category] | $X | $Y | +/- $Z |

## Next Steps
- [Next step with owner and date]
```

## Tips

- If you have last week's report, share it so Claude can track progress and trends
- For recurring weekly reports, save a template with `/docs:template` so future reports pre-fill your team structure
- You can paste raw Slack messages or email threads — Claude will extract the relevant data
- Add `--verbose` to get a longer, more detailed report
