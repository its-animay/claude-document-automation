| Aspect | Details |
|--------|---------|
| **Description** | Generate a structured CSV spreadsheet with headers, data rows, and formula suggestions from described data or raw inputs |
| **Argument** | `<data description, raw numbers, or requirements>` |
| **Usage** | `/docs:spreadsheet` |

---

## Overview

Creates CSV spreadsheets from data descriptions, raw numbers, or unstructured inputs. Produces clean tabular data with proper headers, data types, and formula suggestions. Output is saved as `.csv` for universal compatibility with Excel, Google Sheets, and Numbers.

## How It Works

```
User describes data or pastes raw numbers
        │
        ▼
┌──────────────────────┐
│ Identify data type    │ ──→ financial / tracking / comparison / inventory
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Extract & structure   │ ──→ data-extraction skill
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Design columns        │ ──→ headers, data types, formulas
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Generate CSV          │
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Save to file          │ ──→ file-conventions skill (.csv)
└──────────────────────┘
```

## What You Can Provide

- A description of the data you need to track ("I need a budget tracker with categories and monthly columns")
- Raw numbers pasted from an email or chat ("Q1 was $45k, Q2 was $52k, Q3 was $48k")
- A list of items with attributes ("track our 10 vendors with name, contact, contract value, renewal date")
- An existing spreadsheet to restructure or clean up
- A request for a specific template (expense report, project tracker, headcount plan)

## Output Format

### CSV File

```csv
Category,January,February,March,Q1 Total
Engineering,"$45,000","$47,000","$46,000","$138,000"
Marketing,"$22,000","$25,000","$23,000","$70,000"
Operations,"$18,000","$18,500","$19,000","$55,500"
Total,"$85,000","$90,500","$88,000","$263,500"
```

### Companion Summary (markdown)

Along with the CSV, generate a markdown summary:

```markdown
# Spreadsheet: [Description]

**File:** [filename].csv
**Rows:** [count]
**Columns:** [count]

## Column Definitions

| Column | Type | Description |
|--------|------|-------------|
| Category | Text | Department or cost center |
| January | Currency | January spend |
| Q1 Total | Currency (Formula) | Sum of Jan + Feb + Mar |

## Suggested Formulas

When you open this CSV in Excel or Google Sheets, add these formulas:

| Cell | Formula | Purpose |
|------|---------|---------|
| E2 | `=SUM(B2:D2)` | Q1 total for row |
| B5 | `=SUM(B2:B4)` | Monthly total |

## Notes
- [Any assumptions made about the data]
- [Data gaps that need to be filled]
```

## Common Spreadsheet Types

### Budget Tracker
```
/docs:spreadsheet budget tracker for Q1
```
Columns: Category, Month 1-3, Quarterly Total, Budget, Variance

### Project Tracker
```
/docs:spreadsheet project tracker
```
Columns: Task, Owner, Status, Priority, Start Date, Due Date, Progress, Notes

### Expense Report
```
/docs:spreadsheet expense report
```
Columns: Date, Description, Category, Amount, Receipt, Approved By

### Comparison Table
```
/docs:spreadsheet vendor comparison
```
Columns: Vendor, Feature 1-N, Price, Rating, Notes

## CSV Rules

- Always include a header row as the first line
- Wrap values containing commas in double quotes
- Use consistent number formatting within each column
- Currency values include the $ sign and commas for thousands
- Dates use YYYY-MM-DD format
- Empty cells are left blank (no "N/A" or "-" unless meaningful)

## Tips

- If you want Excel formulas, Claude will provide them as suggestions in the companion markdown since CSV doesn't support formulas natively
- For large datasets (50+ rows), describe the pattern and Claude will generate representative data you can extend
- You can paste messy data and ask Claude to clean it into a proper spreadsheet
- Specify the audience if the spreadsheet is for a specific tool (Google Sheets vs Excel)
