| Aspect | Details |
|--------|---------|
| **Description** | Transform raw meeting notes, transcripts, or chat logs into structured minutes with action items, decisions, and follow-ups |
| **Argument** | `<raw notes, transcript, or chat log>` |
| **Usage** | `/docs:meeting-notes` |

---

## Overview

Takes messy meeting inputs — handwritten bullet points, full transcripts, Slack threads, or verbal brain dumps — and produces clean, structured meeting minutes. Automatically extracts decisions, action items with owners and deadlines, and key discussion points.

## How It Works

```
User pastes raw meeting content
        │
        ▼
┌──────────────────────┐
│ Identify input type   │ ──→ transcript / notes / chat / audio summary
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Extract structured    │ ──→ data-extraction skill
│ data                  │     (people, decisions, actions, topics)
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Generate minutes      │ ──→ document-standards skill
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Save to file          │ ──→ file-conventions skill
└──────────────────────┘
```

## What You Can Provide

- Raw bullet-point notes from a meeting
- A full transcript (copy-pasted or from a recording tool)
- A Slack or Teams thread where a discussion happened
- A voice memo summary ("we talked about X, decided Y, Alice will do Z")
- Meeting context: who attended, what the meeting was about, when it was

## Output Format

```markdown
# Meeting Notes: [Meeting Title]

**Date:** YYYY-MM-DD
**Time:** HH:MM - HH:MM
**Location:** [Room / Zoom / Google Meet]
**Attendees:** [Name 1], [Name 2], [Name 3]
**Notetaker:** [Name or "Auto-generated"]
**Status:** Draft

---

## Agenda
1. [Topic 1]
2. [Topic 2]
3. [Topic 3]

## Discussion

### [Topic 1]
- [Key point discussed]
- [Different perspective raised by Name]
- [Data or context shared]

### [Topic 2]
- [Key point discussed]
- [Question raised: "..."]

## Decisions Made

| # | Decision | Decided By | Date |
|---|----------|-----------|------|
| 1 | [Decision statement] | [Name/Group] | YYYY-MM-DD |
| 2 | [Decision statement] | [Name/Group] | YYYY-MM-DD |

## Action Items

| # | Action | Owner | Deadline | Status |
|---|--------|-------|----------|--------|
| 1 | [Specific task] | [Name] | YYYY-MM-DD | Pending |
| 2 | [Specific task] | [Name] | YYYY-MM-DD | Pending |

## Open Questions
- [Question that was not resolved — needs follow-up]

## Next Meeting
- **Date:** YYYY-MM-DD
- **Agenda preview:** [Topics to cover]
```

## Handling Specific Input Types

### From a transcript
- Remove filler words (um, uh, like, you know)
- Consolidate repeated points into single statements
- Attribute key statements to speakers when identifiable
- Preserve direct quotes for important decisions

### From Slack/chat logs
- Collapse threaded replies into single discussion points
- Ignore emoji reactions unless they indicate a decision (thumbs up = approved)
- Extract links shared and note their context

### From bullet-point notes
- Expand abbreviations
- Add structure and context where missing
- Flag items that are ambiguous ("not sure what 'fix the thing' refers to — please clarify")

## Tips

- Include the meeting invite or agenda at the start for better structure
- If you missed who said what, that's fine — Claude will focus on content rather than attribution
- For recurring meetings (standups, weekly syncs), save a template with `/docs:template`
- You can paste notes from multiple people and Claude will merge them
