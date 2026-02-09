# Document Automation Plugin — Complete Use Case Reference

A comprehensive guide covering every use case for the Document Automation plugin for Claude Cowork.

**Plugin:** `document-automation`
**Platform:** Claude Cowork
**Repo:** https://github.com/its-animay/claude-document-automation

---

## Table of Contents

1. [Report Generation](#1-report-generation)
2. [Proposal Creation](#2-proposal-creation)
3. [Meeting Notes](#3-meeting-notes)
4. [Spreadsheet Generation](#4-spreadsheet-generation)
5. [Presentation Outlines](#5-presentation-outlines)
6. [Template Management](#6-template-management)
7. [Auto-Triggered Skills](#7-auto-triggered-skills)
8. [Chained Workflows](#8-chained-workflows)
9. [Industry Use Cases](#9-industry-use-cases)
10. [Input Format Examples](#10-input-format-examples)

---

## 1. Report Generation

**Command:** `/docs:report`

### Use Cases

| # | Use Case | Input | Output |
|---|----------|-------|--------|
| 1 | Weekly status update | Bullet points from the week | Highlights, progress table, blockers, next steps |
| 2 | Project summary for executives | Project description + metrics | Executive summary, timeline, budget, risks |
| 3 | Quarterly business review | Q data + accomplishments | QBR with KPIs, trends, year-over-year comparison |
| 4 | Incident post-mortem | Incident timeline + impact | Root cause analysis, timeline, remediation actions |
| 5 | Monthly client report | Client project updates | Deliverables, milestones, upcoming work |
| 6 | Sprint retrospective | Retro notes from the team | What went well, what didn't, improvement actions |
| 7 | Department annual review | Year of highlights | Accomplishments, metrics, goals for next year |
| 8 | Daily standup log | Per-person bullet points | Formatted standup with blockers highlighted |
| 9 | Release notes | Feature list + bug fixes | User-facing changelog with features, fixes, known issues |
| 10 | Compliance/audit report | Findings + remediation | Findings table, risk ratings, remediation deadlines |
| 11 | Sales pipeline report | Deal data + forecast | Pipeline summary, win/loss analysis, forecast |
| 12 | Marketing campaign report | Campaign metrics | Performance by channel, ROI, recommendations |
| 13 | Engineering velocity report | Sprint metrics | Velocity chart data, burndown, capacity planning |
| 14 | Customer health report | NPS + usage data | Health scores, churn risk, engagement trends |
| 15 | Board meeting report | Company-wide updates | Financials, growth, product, team, strategic updates |

### Example Flows

**Weekly status:**
```
User: /docs:report weekly
Claude: What team or project is this for?
User: Platform Engineering
Claude: Share your notes from this week.
User: - shipped auth v2 to prod, fixed 3 P1 bugs, started db migration
       planning, blocked on infra for staging env, hired 2 new engineers
Claude: [Generates full weekly report with metadata, summary, highlights,
         progress table, blockers, next week priorities, action items]
```

**Incident post-mortem:**
```
User: /docs:report incident
Claude: What was the incident?
User: Payment processing was down for 45 min on Feb 5. Root cause was a
      bad config deploy. Affected ~2000 transactions. Rollback fixed it.
Claude: [Generates post-mortem: timeline, impact, root cause, contributing
         factors, remediation actions with owners and deadlines, prevention measures]
```

**From Slack messages:**
```
User: /docs:report weekly
User: [Pastes 30 Slack messages from #engineering channel]
Claude: [Data extraction skill parses the messages, identifies updates per person,
         generates formatted weekly report with proper attribution]
```

### Report Variants

| Variant | Command | Difference |
|---------|---------|-----------|
| Weekly | `/docs:report weekly` | Short, focused on this week vs last week |
| Monthly | `/docs:report monthly` | Broader, includes metrics trends |
| Quarterly | `/docs:report quarterly` | Strategic, includes YoY comparisons |
| Project | `/docs:report project` | Scope-focused with timeline and budget |
| Custom | `/docs:report` | Claude asks what kind of report you need |

---

## 2. Proposal Creation

**Command:** `/docs:proposal`

### Use Cases

| # | Use Case | Input | Output |
|---|----------|-------|--------|
| 1 | New project proposal | Project idea + goals | Scope, timeline, budget, risks, team plan |
| 2 | Budget request | What you need + justification | Line items, ROI analysis, alternatives |
| 3 | Vendor selection | Requirements + vendor list | Scored comparison matrix, recommendation |
| 4 | Process improvement | Pain points + proposed changes | Current state, future state, implementation plan |
| 5 | Hiring proposal | Role description + justification | Headcount plan, JD, budget impact |
| 6 | Technology migration | Current stack + target | Migration phases, risks, rollback plan |
| 7 | Partnership proposal | Opportunity + mutual benefits | Terms, value proposition, joint roadmap |
| 8 | Office/workspace change | Requirements + options | Cost comparison, timeline, recommendation |
| 9 | Product feature proposal | User research + feature spec | Problem, solution, success metrics, effort estimate |
| 10 | Training program proposal | Skills gap + program outline | Curriculum, timeline, cost, expected outcomes |
| 11 | M&A due diligence brief | Target company info | Financials, risks, synergies, integration plan |
| 12 | Research initiative | Research question + methodology | Objectives, approach, budget, expected output |

### Example Flows

**Project proposal:**
```
User: /docs:proposal
User: We want to rebuild our mobile app in React Native. Currently native
      iOS (Swift) and Android (Kotlin), 4 devs each. Goal is to unify
      to one codebase and ship faster.
Claude: Who is the audience for this proposal?
User: CTO and VP Engineering
Claude: What's the timeline expectation?
User: 6 months max, budget flexible
Claude: [Generates executive-level proposal: problem statement, proposed
         solution, scope (in/out), 3-phase timeline, team restructuring
         plan, budget with line items, risk matrix, success criteria]
```

**Vendor selection:**
```
User: /docs:proposal vendor comparison for CRM tools
User: Comparing Salesforce, HubSpot, and Pipedrive. Team of 15 sales reps.
      Budget $50k/year. Need strong API, reporting, and email integration.
Claude: [Generates comparison proposal: requirements matrix scored 1-5 per
         vendor, cost breakdown (per seat, implementation, training),
         pros/cons, integration analysis, recommendation with justification]
```

### Audience-Aware Tone

| Audience | Tone | Emphasis |
|----------|------|----------|
| C-suite (CEO, CTO) | Strategic, concise | ROI, risk, timeline |
| VP/Director | Tactical, data-driven | Metrics, resource needs, tradeoffs |
| Technical lead | Detailed, technical | Architecture, implementation, dependencies |
| External client | Professional, polished | Value proposition, deliverables, terms |
| Board of directors | Formal, high-level | Financials, market position, strategy |

---

## 3. Meeting Notes

**Command:** `/docs:meeting-notes`

### Use Cases

| # | Use Case | Input | Output |
|---|----------|-------|--------|
| 1 | Raw bullet points | Fragments, abbreviations | Structured minutes with sections |
| 2 | Zoom/Meet transcript | Full auto-transcript | Clean summary, filler removed |
| 3 | Slack thread | Copy-pasted messages | Formatted notes with attribution |
| 4 | Voice memo summary | Verbal brain dump | Formal meeting minutes |
| 5 | Multi-person notes merge | Notes from 3 attendees | Deduplicated, merged minutes |
| 6 | Client meeting follow-up | Call notes + emails | Internal summary + client email draft |
| 7 | Board meeting minutes | Formal discussion | Official format with motions, votes |
| 8 | Daily standup | Quick per-person updates | Formatted log with blockers flagged |
| 9 | Interview debrief | Interviewer notes | Scorecard with recommendation format |
| 10 | Workshop/brainstorm | Ideas, sticky notes | Grouped by theme, ranked |
| 11 | All-hands Q&A | Questions + answers from town hall | Organized FAQ with follow-up items |
| 12 | 1-on-1 notes | Manager/report conversation | Goals discussed, feedback given, action items |
| 13 | Sales discovery call | Prospect conversation | Pain points, requirements, next steps, deal qualification |
| 14 | Design review | Feedback on mockups | Feedback grouped by screen, decisions, revisions needed |
| 15 | Sprint planning | Task discussion + estimates | Committed items with story points, owners, dependencies |

### Example Flows

**From transcript:**
```
User: /docs:meeting-notes
User: [Pastes 2000-word Zoom transcript with timestamps and speaker labels]
Claude: [Produces: attendees list, 4 agenda topics, key discussion points
         per topic with speaker attribution, 3 decisions made, 6 action
         items with owners/deadlines, 2 open questions, next meeting date]
```

**From Slack:**
```
User: /docs:meeting-notes
User: Here's the Slack thread from our async standup today:
      @alice: shipped the payments feature, starting on search today
      @bob: still blocked on the API key from vendor, pinged them again
      @carol: PR reviews done, will pair with bob on vendor issue
Claude: [Generates standup log: per-person updates, 1 blocker flagged
         (Bob — vendor API key), 1 collaboration item (Carol + Bob)]
```

**Multi-source merge:**
```
User: /docs:meeting-notes
User: Here are notes from 3 people who attended the product roadmap meeting:
      [Person A's notes] [Person B's notes] [Person C's notes]
Claude: [Merges all three, deduplicates, notes where accounts differ,
         produces single unified set of minutes]
```

### Input Type Detection

| Input Indicators | Classified As | Processing |
|-----------------|--------------|------------|
| "From:", "Subject:", "Re:" | Email thread | Deduplicate replies, extract decisions |
| Timestamps + usernames | Chat/Slack log | Collapse threads, extract links |
| Speaker labels, "um", "uh" | Transcript | Remove filler, consolidate repeated points |
| Bullet fragments, abbreviations | Raw notes | Expand abbreviations, add structure |
| Consistent formatting, headers | Already structured | Light cleanup, extract actions |

---

## 4. Spreadsheet Generation

**Command:** `/docs:spreadsheet`

### Use Cases

| # | Use Case | Input | Output |
|---|----------|-------|--------|
| 1 | Budget tracker | "Track monthly spend by dept" | CSV: departments x months, totals |
| 2 | Project tracker | "20 tasks with status" | CSV: task, owner, status, priority, dates |
| 3 | Expense report | "LA trip expenses" | CSV: date, description, category, amount |
| 4 | Vendor comparison | "Compare 5 CRM tools" | CSV: features x vendors, scores |
| 5 | Headcount plan | "Hiring plan Q2-Q4" | CSV: role, dept, start date, salary, status |
| 6 | OKR tracker | "Q1 objectives" | CSV: objective, key result, target, actual |
| 7 | Inventory list | "50 hardware assets" | CSV: tag, type, assigned to, location |
| 8 | Survey results | "Survey responses" | CSV: question, response counts, percentages |
| 9 | Revenue forecast | "12-month projection" | CSV: monthly revenue, assumptions, YoY |
| 10 | Contact list | "30 client contacts" | CSV: name, company, role, email, phone |
| 11 | Time tracking | "Team hours this sprint" | CSV: person, task, hours, billable |
| 12 | Risk register | "Project risks" | CSV: risk, likelihood, impact, mitigation, owner |
| 13 | Feature comparison | "Compare our product vs competitors" | CSV: feature x product matrix |
| 14 | Invoice tracker | "Outstanding invoices" | CSV: client, invoice #, amount, due date, status |
| 15 | KPI dashboard data | "Monthly KPIs for dashboard" | CSV: metric, Jan-Dec, target, variance |

### Example Flows

**Budget tracker:**
```
User: /docs:spreadsheet
User: Marketing budget for Q1. SEO $12k, paid ads $25k, content $8k,
      events $15k, tools $5k. Need monthly breakdown.
Claude: [Generates CSV]:
        Category,January,February,March,Q1 Total,Budget,Variance
        SEO,"$4,000","$4,000","$4,000","$12,000","$12,000","$0"
        Paid Ads,"$8,000","$9,000","$8,000","$25,000","$25,000","$0"
        ...
        [Plus companion markdown with column definitions and Excel formulas]
```

**From messy data:**
```
User: /docs:spreadsheet
User: Clean up this data: john - 3 deals closed $45k, sarah - 5 deals
      $72k, mike - 2 deals $28k, total pipeline is about $500k
Claude: [Generates clean CSV]:
        Rep,Deals Closed,Revenue,Pipeline,Close Rate
        John,3,"$45,000","$167,000",27%
        Sarah,5,"$72,000","$167,000",43%
        Mike,2,"$28,000","$166,000",17%
        Total,10,"$145,000","$500,000",29%
```

### Output Components

Every spreadsheet command produces two files:

1. **`.csv` file** — the actual data, importable into any spreadsheet tool
2. **Companion `.md` file** — column definitions, formula suggestions, assumptions, notes

### Formula Suggestions

Since CSV can't contain formulas, the companion markdown includes them:

| Scenario | Suggested Formula | Purpose |
|----------|------------------|---------|
| Row totals | `=SUM(B2:D2)` | Sum across months |
| Column totals | `=SUM(B2:B10)` | Sum down a category |
| Variance | `=E2-F2` | Budget vs actual |
| Percentage | `=B2/B$11` | Share of total |
| Running total | `=B2+A2` | Cumulative sum |
| YoY growth | `=(B2-B_lastyear)/B_lastyear` | Year-over-year change |

---

## 5. Presentation Outlines

**Command:** `/docs:presentation`

### Use Cases

| # | Use Case | Input | Output |
|---|----------|-------|--------|
| 1 | Quarterly business review | Q metrics + highlights | 15 slides: data, charts, narrative |
| 2 | Investor pitch | Company overview + traction | 12 slides: standard VC format |
| 3 | Product launch | Features + value prop | 10 slides: demo flow, benefits, pricing |
| 4 | Team all-hands | Department updates | 20 slides: updates, recognition, Q&A |
| 5 | Training/onboarding | Topic + objectives | 15 slides: concepts, examples, exercises |
| 6 | Project kickoff | Plan + team roles | 10 slides: why, what, who, when, how |
| 7 | Sales demo | Features + pain points | 8 slides: problem, solution, proof, pricing |
| 8 | Conference talk | Topic + audience | 20 slides: storytelling arc, speaker notes |
| 9 | Strategy presentation | Plan + data | 15 slides: analysis, options, recommendation |
| 10 | Customer case study | Client story + results | 10 slides: before/after, metrics, testimonial |
| 11 | Fundraising deck | Metrics + vision | 12 slides: problem, solution, market, team, ask |
| 12 | Internal training | Process + best practices | 12 slides: overview, steps, do/don't, quiz |
| 13 | Year in review | Annual highlights | 20 slides: accomplishments, data, team, outlook |
| 14 | Competitive analysis | Market landscape | 10 slides: positioning, comparison, advantages |
| 15 | Change management | What's changing + why | 8 slides: why, what, impact, timeline, support |

### Example Flows

**Investor pitch:**
```
User: /docs:presentation pitch deck for Series A
Claude: Tell me about your company — what do you do, key metrics, and what
        you're raising.
User: AI-powered contract review for legal teams. ARR $2M, 80 customers,
      growing 3x YoY. Raising $10M Series A.
Claude: [Generates 12-slide pitch deck]:
        1. Title + tagline
        2. Problem: contract review is manual, slow, error-prone
        3. Solution: AI that reads contracts in seconds
        4. Product demo flow (3 screenshot descriptions)
        5. Market size: $15B legal tech TAM
        6. Traction: ARR, customer count, growth chart
        7. Business model: SaaS, per-seat pricing
        8. Competitive landscape: 2x2 matrix
        9. Team: founders + key hires
        10. Financials: revenue projection, unit economics
        11. The ask: $10M for team + product expansion
        12. Contact + Q&A
        [Each slide with content, visual suggestion, speaker notes]
```

### Slide Count by Duration

| Duration | Slides | Pacing |
|----------|--------|--------|
| 5 min | 5-7 | Fast, key points only |
| 10 min | 8-10 | Focused, one idea per slide |
| 15 min | 10-12 | Standard pace |
| 30 min | 15-18 | Room for detail and discussion |
| 45 min | 18-22 | Includes interactive sections |
| 60 min | 20-25 | Includes breaks and exercises |

### Narrative Structures

| Presentation Type | Arc |
|-------------------|-----|
| Pitch / persuasion | Problem → Solution → Proof → Ask |
| Status update | Context → Data → Analysis → Plan |
| Training | Why → What → How → Practice |
| Strategy | Where we are → Where we're going → How we get there |
| Case study | Challenge → Approach → Results → Lessons |

---

## 6. Template Management

**Command:** `/docs:template`

### Use Cases

| # | Use Case | Command | What Happens |
|---|----------|---------|-------------|
| 1 | Create a template | `/docs:template create weekly standup` | Generates with `{{variables}}`, saves to `TEMPLATES/` |
| 2 | List all templates | `/docs:template list` | Table: name, category, description, variables |
| 3 | Apply a template | `/docs:template apply project proposal` | Prompts for values, generates filled doc |
| 4 | Initialize library | `/docs:template` (first time) | Creates `TEMPLATES/` with 3 starter templates |
| 5 | Save doc as template | "Save this as a template" | Extracts structure, adds `{{variables}}` |
| 6 | Edit a template | Edit the `.md` file directly | Templates are human-editable |
| 7 | Share with team | Copy `TEMPLATES/` to shared drive | Portable markdown files |
| 8 | Create from example | "Make a template like this report" | Generalizes the specific doc into a reusable skeleton |
| 9 | Delete a template | "Remove the old standup template" | Deletes from `TEMPLATES/` |
| 10 | Duplicate + modify | "Copy the weekly report but add a metrics section" | Clones and adds new sections |

### Template Directory Structure

```
TEMPLATES/
├── reports/
│   ├── weekly-status.md
│   ├── project-summary.md
│   ├── quarterly-review.md
│   └── incident-postmortem.md
├── proposals/
│   ├── project-proposal.md
│   ├── budget-request.md
│   └── vendor-comparison.md
├── meetings/
│   ├── meeting-minutes.md
│   ├── standup-notes.md
│   └── interview-debrief.md
├── presentations/
│   ├── project-kickoff.md
│   └── quarterly-review.md
└── custom/
    └── (user-created templates)
```

### Variable System

| Variable | Auto-Filled? | Example Value |
|----------|-------------|---------------|
| `{{date}}` | Yes | 2026-02-09 |
| `{{year}}` | Yes | 2026 |
| `{{author}}` | Yes (if known) | Animay Tiwari |
| `{{project_name}}` | No — asks user | Platform Rebuild |
| `{{team_name}}` | No — asks user | Engineering |
| `{{audience}}` | No — asks user | VP Engineering |
| `{{week_ending}}` | No — asks user | 2026-02-07 |

---

## 7. Auto-Triggered Skills

These activate automatically — no user action needed.

### Document Standards

| What It Enforces | Rule |
|-----------------|------|
| Title | Every doc has an H1 title |
| Metadata block | Date, author, status below title |
| Heading hierarchy | H1 → H2 → H3, no skipping |
| Paragraphs | Max 3-4 sentences each |
| Lists | Bullets for 3+ items, numbered only when order matters |
| Tone | Professional, clear, active voice, no filler phrases |
| Action items | Always have owner + deadline |
| Dates | YYYY-MM-DD in metadata, human-readable in body |
| Currency | Symbol + two decimals ($1,234.56) |
| Status labels | Draft / In Review / Final / Archived |

### Data Extraction

| Input Type | How It's Detected | What Gets Extracted |
|-----------|-------------------|-------------------|
| Email thread | "From:", "Subject:", "Re:" | Participants, decisions, action items |
| Slack/chat log | Timestamps, usernames | Updates, links shared, decisions |
| Meeting transcript | Speaker labels, filler words | Key points, decisions, actions |
| Raw notes | Bullet fragments, abbreviations | Expanded and structured data |
| Mixed/messy | No consistent format | Best-effort parse with flags for ambiguity |

### Template Management (auto)

| Trigger | Behavior |
|---------|----------|
| User runs any `/docs:` command | Checks `TEMPLATES/` for matching template first |
| Match found | Offers to use template or generate from scratch |
| No match | Generates from scratch, offers to save as template after |
| No `TEMPLATES/` directory | Works normally, no template features |

### File Conventions (auto)

| Rule | Example |
|------|---------|
| Date prefix | `2026-02-09-report-weekly.md` |
| Type keyword | `report`, `proposal`, `meeting`, `data`, `slides`, `template` |
| Lowercase hyphens | No spaces, no underscores |
| Extension by type | `.md` for docs, `.csv` for spreadsheets |
| No overwrite | Warns if file exists before writing |
| Versioning | `-v2`, `-v3` suffix when user requests revisions |

---

## 8. Chained Workflows

Combine commands for end-to-end document pipelines.

### Meeting → Report → Presentation

```
Step 1: /docs:meeting-notes
        Input: Zoom transcript from product roadmap meeting
        Output: 2026-02-09-meeting-product-roadmap.md

Step 2: /docs:report project
        Input: "Use the meeting notes from today"
        Output: 2026-02-09-report-product-roadmap.md
        (Claude reads the meeting notes file and incorporates decisions)

Step 3: /docs:presentation
        Input: "Create a deck from the product roadmap report"
        Output: 2026-02-09-slides-product-roadmap.md
        (Claude structures the report content into slides)
```

### Data → Spreadsheet → Report

```
Step 1: /docs:spreadsheet
        Input: "Organize our Q1 expenses: eng $150k, marketing $80k, ops $60k"
        Output: 2026-02-09-data-q1-expenses.csv

Step 2: /docs:report quarterly
        Input: "Q1 review using the expense data"
        Output: 2026-02-09-report-q1-review.md
        (Claude references the CSV data in the report)
```

### Proposal → Presentation → Spreadsheet

```
Step 1: /docs:proposal
        Input: "New mobile app project, budget $200k, 6 months"
        Output: 2026-02-09-proposal-mobile-app.md

Step 2: /docs:presentation
        Input: "Turn the mobile app proposal into a pitch deck"
        Output: 2026-02-09-slides-mobile-app.md

Step 3: /docs:spreadsheet
        Input: "Break down the $200k budget from the proposal by month"
        Output: 2026-02-09-data-mobile-app-budget.csv
```

### Interview → Notes → Spreadsheet

```
Step 1: /docs:meeting-notes (x5 interviews)
        Input: Interview notes for each candidate
        Output: 5 meeting note files

Step 2: /docs:spreadsheet
        Input: "Compare all 5 candidates from the interview notes"
        Output: Candidate comparison matrix with scores
```

### Template → Recurring Report

```
Step 1: /docs:template create weekly engineering report
        Output: TEMPLATES/reports/weekly-engineering.md

Step 2: Every Friday: /docs:template apply weekly engineering report
        Claude asks for this week's data, generates filled report
        Output: 2026-02-09-report-weekly-engineering.md
```

---

## 9. Industry Use Cases

### Software Engineering

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Sprint retro summary | `/docs:report` | Retro notes → structured report with improvement actions |
| Technical design doc | `/docs:proposal` | RFC/design proposal with architecture, tradeoffs, plan |
| Release notes | `/docs:report` | Git log + feature list → user-facing changelog |
| Sprint planning log | `/docs:spreadsheet` | Tasks with story points, owners, sprint assignment |
| Architecture decision record | `/docs:template` | ADR template with context, decision, consequences |
| Postmortem | `/docs:report incident` | Incident timeline → full post-mortem with RCA |
| Onboarding guide | `/docs:presentation` | New hire training slides with codebase overview |

### Product Management

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| PRD from stakeholder notes | `/docs:proposal` | Meeting notes → full product requirements document |
| Competitive analysis | `/docs:spreadsheet` | Feature comparison matrix across competitors |
| Roadmap presentation | `/docs:presentation` | Quarterly roadmap deck for leadership |
| User research synthesis | `/docs:meeting-notes` | Interview transcripts → insight summary |
| Feature prioritization | `/docs:spreadsheet` | RICE scoring matrix for feature backlog |
| OKR tracking | `/docs:spreadsheet` + `/docs:report` | OKR spreadsheet + quarterly progress report |
| Go-to-market brief | `/docs:proposal` | Launch plan with timeline, channels, messaging |

### Sales & Business Development

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Discovery call notes | `/docs:meeting-notes` | Call transcript → pain points, requirements, next steps |
| Client proposal | `/docs:proposal` | Requirements → branded proposal with pricing |
| Pipeline report | `/docs:report` | Deal data → weekly pipeline report for leadership |
| Competitor comparison | `/docs:spreadsheet` | Feature/pricing matrix for prospect conversations |
| Pitch deck | `/docs:presentation` | Company pitch for investor or partner meetings |
| QBR for client | `/docs:report` + `/docs:presentation` | Quarterly review report + slide deck |
| Deal review tracker | `/docs:spreadsheet` | Deal stages, amounts, close dates, probabilities |

### Operations & Finance

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Monthly budget report | `/docs:report` + `/docs:spreadsheet` | Budget vs actual with narrative explanation |
| Vendor evaluation | `/docs:proposal` | Scored comparison with recommendation |
| Board meeting minutes | `/docs:meeting-notes` | Official format with motions and votes |
| Expense reconciliation | `/docs:spreadsheet` | Categorized expenses with variance analysis |
| Financial review deck | `/docs:presentation` | Quarterly financial slides for board |
| Process documentation | `/docs:meeting-notes` → `/docs:template` | Interview SMEs → create process doc template |
| Audit preparation | `/docs:spreadsheet` + `/docs:report` | Evidence tracker + narrative compliance report |

### HR & People Operations

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Interview debrief | `/docs:meeting-notes` | Interviewer notes → structured scorecard |
| Hiring proposal | `/docs:proposal` + `/docs:spreadsheet` | Headcount justification + budget impact |
| Onboarding training | `/docs:presentation` | New hire orientation slides |
| Survey analysis | `/docs:spreadsheet` + `/docs:report` | Response data + insight report |
| Performance review templates | `/docs:template` | Reusable review forms with `{{variables}}` |
| All-hands deck | `/docs:presentation` | Company update with department sections |
| Compensation analysis | `/docs:spreadsheet` | Salary bands, market data, equity ranges |

### Marketing

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Campaign brief | `/docs:proposal` | Strategy, channels, budget, timeline, KPIs |
| Content calendar | `/docs:spreadsheet` | Topics, dates, channels, owners, status |
| Campaign report | `/docs:report` | Performance metrics, ROI, recommendations |
| Brand presentation | `/docs:presentation` | Brand guidelines deck for new team members |
| Event planning tracker | `/docs:spreadsheet` | Venues, costs, tasks, deadlines |
| Customer case study | `/docs:presentation` | Before/after story with metrics |
| Webinar follow-up | `/docs:meeting-notes` | Q&A transcript → FAQ + follow-up email |

### Legal & Compliance

| Workflow | Command | Specific Use |
|----------|---------|-------------|
| Contract review notes | `/docs:meeting-notes` | Review discussion → key terms, risks, action items |
| Compliance report | `/docs:report` | Findings, risk ratings, remediation timeline |
| Policy proposal | `/docs:proposal` | New policy with rationale, scope, implementation |
| Regulatory tracker | `/docs:spreadsheet` | Requirements, status, deadlines, owners |
| Board resolution minutes | `/docs:meeting-notes` | Official format with votes and resolutions |
| Training on new policy | `/docs:presentation` | Policy overview slides for staff |

---

## 10. Input Format Examples

The plugin accepts any messy input. Here's what each looks like in practice.

### Raw bullet points
```
- shipped auth v2
- fixed prod bug with payments
- started planning db migration
- blocked on infra team
- hired 2 engineers (start march)
```

### Email thread
```
From: Alice <alice@company.com>
Subject: Re: Q1 Planning

Bob, I think we should prioritize the API rewrite. The current one is
holding back the mobile team.

> From: Bob
> I agree, but we need to budget for it. Can you put together a proposal?
```

### Slack conversation
```
[10:32] @alice: shipped the payments feature to staging
[10:33] @bob: nice! I'll review the PR today
[10:45] @carol: heads up — the vendor API key expired, I'm renewing it
[10:46] @bob: that's what was blocking my integration test
[11:02] @alice: standup summary: payments done, search starting today
```

### Meeting transcript
```
Alice: So the main thing we need to decide today is the timeline for v2.
Bob: I think Q2 is realistic if we start now.
Alice: What about the dependency on the new API?
Carol: The API should be ready by end of March. I can confirm with the team.
Alice: OK let's plan for Q2 launch with the API as a dependency.
Bob: Agreed. I'll draft the project plan this week.
```

### Verbal brain dump
```
ok so we had the meeting with the client, they loved the demo but want
changes to the dashboard, specifically they want real-time updates not
just daily refreshes, oh and they asked about pricing for 50 seats,
sarah said she'd send the pricing by friday, and we need to schedule
a follow-up for next wednesday
```

---

## Summary

| Command | Use Cases | Output Types |
|---------|-----------|-------------|
| `/docs:report` | 15 | Status, project, quarterly, incident, compliance, pipeline |
| `/docs:proposal` | 12 | Project, budget, vendor, migration, hiring, partnership |
| `/docs:meeting-notes` | 15 | Minutes, transcript summary, Slack digest, debrief, standup |
| `/docs:spreadsheet` | 15 | Budget, tracker, comparison, forecast, inventory, contacts |
| `/docs:presentation` | 15 | Pitch, update, training, kickoff, demo, case study |
| `/docs:template` | 10 | Create, list, apply, save, share, edit templates |
| Auto skills | 4 | Standards, extraction, templates, file conventions |

**Total: 86 documented use cases across 7 industries**
