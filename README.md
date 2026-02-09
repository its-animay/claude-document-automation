# Document Automation Plugin

A Claude Cowork plugin that automates document creation workflows — generate reports, proposals, meeting notes, spreadsheets, and presentations from raw inputs, templates, and data.

## Commands

| Command | Description |
|---------|-------------|
| `/docs:report` | Generate status reports, weekly updates, project summaries |
| `/docs:proposal` | Create business or project proposals from requirements |
| `/docs:meeting-notes` | Structure raw notes into formatted minutes with action items |
| `/docs:spreadsheet` | Generate CSV spreadsheets with headers, data, and formula suggestions |
| `/docs:presentation` | Create slide deck outlines with content and speaker notes |
| `/docs:template` | Create, list, or apply reusable document templates |

## Skills

| Skill | Purpose |
|-------|---------|
| Document Standards | Enforces consistent formatting, tone, and structure across all documents |
| Template Management | Manages the TEMPLATES/ directory for reusable document skeletons |
| Data Extraction | Parses messy inputs (emails, chat logs, transcripts) into structured data |
| File Conventions | Naming conventions, output directories, and version management |

## Connectors

Optionally integrates with:
- **Google Drive** — save docs directly to Drive
- **Notion** — pull context from wikis, sync meeting notes
- **Slack** — extract data from threads and channels
- **Microsoft 365** — create Word, Excel, and PowerPoint files

All connectors are optional. The plugin works fully offline with local files.

## Installation

### In Claude Cowork
Install from the plugin directory or add the marketplace:
```
/plugin marketplace add its-animay/claude-document-automation
/plugin install document-automation@claude-document-automation
```

### For Development
```bash
claude --plugin-dir /path/to/claude-document-automation
```

## Quick Start

1. Open Claude Cowork
2. Type `/docs:report weekly` to generate a weekly status report
3. Paste your raw notes when prompted
4. Claude generates a polished report following document standards
5. Save to local file or connected Drive/OneDrive

## Templates

Create reusable templates:
```
/docs:template create quarterly business review
```

Apply existing templates:
```
/docs:template apply weekly status report
```

Browse available templates:
```
/docs:template list
```
