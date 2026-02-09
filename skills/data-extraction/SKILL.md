# Data Extraction

**Description:** Extracts structured data from messy, unstructured inputs like emails, chat logs, meeting transcripts, and raw notes.

---

## Overview

Real-world inputs are messy. Users paste in email threads, Slack conversations, raw meeting notes with typos, or bullet-point brain dumps. This skill defines how to parse these inputs into clean, structured data that commands can use to generate polished documents.

## When to Use

This skill activates automatically whenever a command receives input that is not already structured. Signs of unstructured input:

- Mixed formatting (some bullets, some paragraphs, some fragments)
- Conversational tone ("so basically what happened was...")
- Multiple speakers or email participants
- Timestamps mixed with content
- Abbreviations, shorthand, incomplete sentences
- Copy-pasted content with headers from other tools

## Extraction Pipeline

### Step 1: Identify Input Type

Classify the input as one of:

| Input Type | Indicators |
|-----------|------------|
| Email thread | "From:", "Subject:", "Re:", forwarded headers |
| Chat/Slack log | Timestamps, usernames, short messages, emoji |
| Meeting transcript | Speaker labels, "um", "uh", conversational flow |
| Raw notes | Bullet fragments, no structure, abbreviations |
| Structured data | Tables, CSV, JSON, consistent formatting |

### Step 2: Extract Core Elements

From any input type, pull out these elements where present:

- **People** — names, roles, titles mentioned
- **Dates** — deadlines, meeting dates, milestones
- **Decisions** — explicit statements like "we agreed", "the decision is"
- **Action items** — tasks assigned with "will do", "to follow up", "action:"
- **Numbers** — budgets, metrics, quantities, percentages
- **Topics** — main themes or agenda items discussed
- **Risks/blockers** — problems, concerns, dependencies flagged

### Step 3: Normalize

- Expand abbreviations (FYI → for your information, ASAP → as soon as possible) unless they are industry-standard
- Fix obvious typos without changing meaning
- Convert informal language to professional tone
- Standardize date formats to YYYY-MM-DD
- Deduplicate repeated information (common in email threads)
- Resolve pronoun references where possible ("he said" → "[Name] said")

### Step 4: Structure

Organize extracted data into a clean intermediate format:

```markdown
## Extracted Data

**Source type:** [email thread / chat log / meeting transcript / raw notes]
**Participants:** [list of people]
**Date(s):** [relevant dates]

### Key Points
1. [Point with context]
2. [Point with context]

### Decisions Made
- [Decision] — decided by [who] on [date]

### Action Items
| Action | Owner | Deadline | Status |
|--------|-------|----------|--------|
| [task] | [name] | [date] | Pending |

### Open Questions
- [Question that was raised but not resolved]
```

## Handling Ambiguity

- If the owner of an action item is unclear, write "Owner: TBD" and flag it
- If a date is mentioned without a year, assume the current year
- If a decision seems contradicted later in the same input, include both and note the contradiction
- If names are abbreviated or partial, use whatever form appears most frequently
- Never invent information that isn't in the input

## Multi-Source Inputs

When the user provides multiple inputs (e.g., "here are the meeting notes and the follow-up email"):

1. Process each source separately first
2. Merge the extracted data, deduplicating
3. Flag any contradictions between sources
4. Note which information came from which source

## Key Notes

- Speed matters — users paste raw content and expect clean output quickly
- Preserve all action items even if they seem minor; let the user decide what to cut
- When in doubt about meaning, quote the original text rather than paraphrasing incorrectly
- This skill feeds into all commands — the cleaner the extraction, the better the final document
