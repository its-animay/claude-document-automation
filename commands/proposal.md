| Aspect | Details |
|--------|---------|
| **Description** | Create a business proposal, project proposal, or budget proposal from requirements, goals, and context |
| **Argument** | `<requirements or topic>` |
| **Usage** | `/docs:proposal` |

---

## Overview

Generates professional proposals ready for stakeholder review. Covers project proposals, business proposals, and budget requests. Takes requirements and context as input and produces a structured document with objectives, scope, timeline, budget, and risk analysis.

## How It Works

```
User describes the proposal need
        │
        ▼
┌──────────────────────┐
│ Classify proposal type│ ──→ project / business / budget
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Extract requirements  │ ──→ data-extraction skill
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Ask clarifying Qs     │ ──→ fill gaps in scope, budget, timeline
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Generate proposal     │ ──→ document-standards skill
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Save to file          │ ──→ file-conventions skill
└──────────────────────┘
```

## What You Can Provide

- A description of the project or initiative
- Goals and success criteria
- Budget constraints or range
- Timeline requirements
- Audience (who will read the proposal)
- Existing research, competitive analysis, or supporting data
- A brief verbal description — Claude will interview you for the rest

## Output Format

### Project Proposal

```markdown
# Project Proposal: [Project Name]

**Date:** YYYY-MM-DD
**Prepared by:** [Author]
**For:** [Audience/Decision Maker]
**Status:** Draft

---

## Executive Summary

[3-5 sentences summarizing the proposal: what you're proposing, why it matters, what you're asking for]

## Problem Statement

[What problem does this project solve? Why is it important now?]

## Proposed Solution

[Describe the approach. What will be built/done/changed?]

### Key Features / Deliverables
1. [Deliverable 1] — [brief description]
2. [Deliverable 2] — [brief description]
3. [Deliverable 3] — [brief description]

## Scope

### In Scope
- [Item 1]
- [Item 2]

### Out of Scope
- [Item 1]
- [Item 2]

## Timeline

| Phase | Description | Duration | Start | End |
|-------|------------|----------|-------|-----|
| Phase 1 | [Description] | [X weeks] | YYYY-MM-DD | YYYY-MM-DD |
| Phase 2 | [Description] | [X weeks] | YYYY-MM-DD | YYYY-MM-DD |

## Budget

| Item | Cost | Notes |
|------|------|-------|
| [Line item 1] | $X | [Justification] |
| [Line item 2] | $X | [Justification] |
| **Total** | **$X** | |

## Success Criteria

| Metric | Target | How Measured |
|--------|--------|-------------|
| [Metric 1] | [Target] | [Method] |

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk 1] | [Low/Med/High] | [Low/Med/High] | [Plan] |

## Team & Resources

| Role | Person | Allocation |
|------|--------|-----------|
| [Role] | [Name] | [% or hours/week] |

## Recommendation

[Clear statement of what you're asking the reader to approve or decide]

## Next Steps
- [Immediate next step with owner]
```

## Tips

- Be specific about the audience — a proposal for a VP looks different than one for a technical lead
- If you have competing options, mention them and Claude will include a comparison table
- For budget proposals, provide as much cost data as you have — even rough estimates help
- Share any previous proposals for this project so Claude can maintain continuity
