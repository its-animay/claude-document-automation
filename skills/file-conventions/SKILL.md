# File Conventions

**Description:** Defines naming conventions, output directory structure, and version management for all generated documents.

---

## Overview

Consistent file naming and organization makes documents easy to find, sort, and manage. This skill defines the rules that all commands follow when saving generated documents to disk.

## Output Directory

All generated documents are saved in the current working directory unless the user specifies otherwise. If the user has a preferred output folder, use it.

Recommended structure for teams:

```
docs/
├── reports/
├── proposals/
├── meeting-notes/
├── spreadsheets/
├── presentations/
└── archive/
```

## File Naming Convention

### Pattern

```
YYYY-MM-DD-document-type-short-description.ext
```

### Rules

- **Date prefix**: Always start with the date in `YYYY-MM-DD` format
- **Document type**: Use a standard type keyword after the date
- **Description**: 2-4 lowercase words separated by hyphens
- **Extension**: `.md` for markdown, `.csv` for spreadsheets, `.html` for presentations
- **No spaces**: Use hyphens only, never underscores or spaces
- **Lowercase**: Everything lowercase except the date

### Type Keywords

| Document Type | Keyword |
|--------------|---------|
| Status report | `report` |
| Project summary | `summary` |
| Business proposal | `proposal` |
| Meeting notes | `meeting` |
| Spreadsheet/data | `data` |
| Presentation | `slides` |
| Template | `template` |

### Examples

```
2026-02-09-report-weekly-engineering.md
2026-02-09-proposal-mobile-app-redesign.md
2026-02-09-meeting-product-roadmap.md
2026-02-09-data-q1-revenue.csv
2026-02-09-slides-investor-update.md
```

## Version Management

### When to Version

- Create a new version when the user makes significant edits and wants to preserve the previous version
- Do NOT auto-version every save — only when the user explicitly asks or when major revisions occur

### Version Naming

Append `-v2`, `-v3` to the filename:

```
2026-02-09-proposal-mobile-app-redesign.md      (original)
2026-02-09-proposal-mobile-app-redesign-v2.md   (revised)
2026-02-09-proposal-mobile-app-redesign-v3.md   (final)
```

### Archive

When a document is superseded or no longer current:
- Move it to an `archive/` subdirectory
- Do not delete old versions unless the user explicitly asks

## File Size Guidelines

- Keep markdown documents under 500 lines for readability
- If a document exceeds this, suggest splitting it into sections or an appendix
- Spreadsheet CSVs have no line limit but should include clear headers
- Presentation outlines should have no more than 20 slides per file

## When the User Specifies a Filename

If the user provides a specific filename, use it as-is. Do not rename or reformat it. Only apply these conventions when the user does not specify a name.

## Key Notes

- Always confirm the output file path with the user before writing
- If a file with the same name already exists, warn before overwriting
- These conventions are defaults — the user's explicit preferences always take priority
