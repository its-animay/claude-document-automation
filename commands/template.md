| Aspect | Details |
|--------|---------|
| **Description** | Create, list, or apply reusable document templates stored in the TEMPLATES/ directory |
| **Argument** | `<action: create / list / apply> [template name]` |
| **Usage** | `/docs:template` |

---

## Overview

Manages the template library stored in `TEMPLATES/`. Create new templates from scratch or from existing documents, browse available templates, or apply a template to generate a new document with variable substitution.

## How It Works

```
User specifies action
        │
        ├── "create" ──→ Generate template with placeholders → Save to TEMPLATES/
        │
        ├── "list"   ──→ Read TEMPLATES/ directory → Display table of available templates
        │
        └── "apply"  ──→ Find template → Ask for variable values → Generate document
```

## Actions

### Create a Template

```
/docs:template create weekly standup notes
```

1. Ask the user what sections the template should have
2. Generate the template with `{{variable}}` placeholders
3. Add the metadata comment block at the top
4. Save to the appropriate `TEMPLATES/` subdirectory
5. Confirm the file path and list all variables

### List Templates

```
/docs:template list
```

1. Read the `TEMPLATES/` directory
2. Parse metadata from each template file
3. Display a table:

```markdown
| # | Name | Category | Description | Variables |
|---|------|----------|-------------|-----------|
| 1 | Weekly Status Report | reports | Standard weekly update | project_name, week_ending, author |
| 2 | Meeting Minutes | meetings | Post-meeting summary | meeting_title, date, attendees |
| 3 | Project Proposal | proposals | Full project proposal | project_name, author, audience |
```

### Apply a Template

```
/docs:template apply weekly status report
```

1. Find the matching template in `TEMPLATES/`
2. Read the template and identify all `{{variables}}`
3. Ask the user for each variable value (auto-fill `{{date}}` and `{{year}}`)
4. Replace all placeholders
5. Save the generated document to the working directory (not in TEMPLATES/)
6. Confirm the output file path

## Template File Format

Every template follows this structure:

```markdown
<!-- TEMPLATE METADATA
name: [Human-readable name]
category: [reports / proposals / meetings / presentations / custom]
description: [One-line description]
variables: [comma-separated list of variable names]
-->

# {{title_variable}}

**Date:** {{date}}
**Author:** {{author}}

---

[Template content with {{placeholders}}]
```

## Default Templates

When the user has no `TEMPLATES/` directory and asks to create one, generate these starter templates:

1. **reports/weekly-status.md** — Weekly status report with highlights, progress table, blockers, and action items
2. **meetings/meeting-minutes.md** — Meeting notes with agenda, discussion, decisions, and action items
3. **proposals/project-proposal.md** — Project proposal with executive summary, scope, timeline, and budget

## Tips

- Templates are just markdown files — the user can edit them manually in any text editor
- Use `/docs:template create` after generating a good document to save its structure for reuse
- Variable names should be descriptive: `{{project_name}}` not `{{pn}}`
- Templates can reference skills: if a template mentions "Apply document-standards," Claude will follow those rules automatically
- Share templates across teams by copying the `TEMPLATES/` directory
