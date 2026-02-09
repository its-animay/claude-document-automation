# Template Management

**Description:** Manages reusable document templates stored in a TEMPLATES/ directory, enabling consistent document creation across projects.

---

## Overview

Templates are pre-built document skeletons stored as markdown files in a `TEMPLATES/` directory within the user's working folder. This skill defines how to create, discover, apply, and maintain these templates. Templates save time by providing consistent starting points for common document types.

## File Location

Templates are stored in the current working directory under:

```
TEMPLATES/
├── reports/
│   ├── weekly-status.md
│   ├── project-summary.md
│   └── quarterly-review.md
├── proposals/
│   ├── project-proposal.md
│   └── budget-proposal.md
├── meetings/
│   ├── meeting-minutes.md
│   └── standup-notes.md
├── presentations/
│   └── project-kickoff.md
└── custom/
    └── (user-created templates)
```

## Template File Format

Every template file must follow this structure:

```markdown
<!-- TEMPLATE METADATA
name: Weekly Status Report
category: reports
description: Standard weekly status update for team leads
variables: project_name, week_ending, author, team_name
-->

# {{project_name}} — Weekly Status Report

**Week Ending:** {{week_ending}}
**Author:** {{author}}
**Team:** {{team_name}}
**Status:** Draft

---

## Highlights
-

## Progress This Week
| Task | Status | Owner | Notes |
|------|--------|-------|-------|
|  |  |  |  |

## Blockers
-

## Next Week
-

## Action Items
| Action | Owner | Deadline |
|--------|-------|----------|
|  |  |  |
```

## How to Interact

### When a user asks to create a document using a template:
1. Check if `TEMPLATES/` exists in the working directory
2. If it exists, search for a matching template by name or category
3. If found, read the template and replace `{{variables}}` with user-provided values
4. If not found, offer to create the document from scratch and optionally save it as a new template

### When a user asks to create a new template:
1. Ask what type of document the template is for
2. Generate the template with the metadata comment block and `{{variable}}` placeholders
3. Save it in the appropriate `TEMPLATES/` subdirectory
4. Confirm the file path and list the variables

### When a user asks to list templates:
1. Read the `TEMPLATES/` directory recursively
2. Parse the metadata comment block from each `.md` file
3. Present a table: Name, Category, Description, Variables

### When no TEMPLATES/ directory exists:
1. Inform the user that no templates directory was found
2. Offer to create the `TEMPLATES/` structure with starter templates
3. If the user agrees, create the directory tree with 3-4 basic templates

## Variable Substitution Rules

- Variables use double curly braces: `{{variable_name}}`
- Variable names are lowercase with underscores: `{{project_name}}`, `{{week_ending}}`
- If a variable value is not provided, leave the placeholder and flag it in the output
- Common auto-filled variables:
  - `{{date}}` — today's date in YYYY-MM-DD format
  - `{{author}}` — the user's name if known from context
  - `{{year}}` — current year

## Key Notes

- Templates are plain markdown files that the user can edit manually at any time
- The metadata comment block is HTML-comment-wrapped so it does not render in markdown viewers
- Always preserve the template file when applying it — never overwrite a template with a filled document
- Save generated documents in the working directory (not in TEMPLATES/)
