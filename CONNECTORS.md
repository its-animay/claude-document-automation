# Connectors

This plugin integrates with external tools via MCP (Model Context Protocol) to enhance document workflows.

## Available Connectors

### Google Drive
- **What it does:** Read and write documents, spreadsheets, and presentations directly to Google Drive
- **Setup:** When prompted, authorize Claude to access your Google Drive. Only folders you share will be accessible.
- **Used by:** All commands — for saving generated docs to Drive instead of local files

### Notion
- **What it does:** Read pages and databases from Notion for context; write generated documents as Notion pages
- **Setup:** When prompted, connect your Notion workspace. Claude can access pages you share with the integration.
- **Used by:** `/docs:report`, `/docs:meeting-notes` — pulls context from Notion wikis and syncs meeting notes

### Slack
- **What it does:** Read messages and threads from Slack channels for data extraction
- **Setup:** When prompted, authorize Claude to read messages from selected channels.
- **Used by:** `/docs:meeting-notes`, `/docs:report` — extracts discussion points, decisions, and action items from Slack threads

### Microsoft 365
- **What it does:** Create and edit Word, Excel, and PowerPoint files in OneDrive/SharePoint
- **Setup:** When prompted, sign in with your Microsoft account. Claude can access your OneDrive files.
- **Used by:** `/docs:spreadsheet` (Excel), `/docs:presentation` (PowerPoint), `/docs:report` and `/docs:proposal` (Word)

## Connector Setup

Connectors are configured automatically when you first use a command that needs them. You will see an authorization prompt in Cowork. Each connector only needs to be authorized once.

If a connector is not available or you prefer not to connect it, all commands still work fully — documents will be saved as local files instead.

## Permissions

| Connector | Read | Write | Required? |
|-----------|------|-------|-----------|
| Google Drive | Yes | Yes | No |
| Notion | Yes | Yes | No |
| Slack | Yes | No | No |
| Microsoft 365 | Yes | Yes | No |

No connector is required. The plugin works entirely offline with local files. Connectors add convenience for teams that use these tools.
