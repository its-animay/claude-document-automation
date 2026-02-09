| Aspect | Details |
|--------|---------|
| **Description** | Create a presentation outline with slide-by-slide content, speaker notes, and visual suggestions from a topic or brief |
| **Argument** | `<topic, brief, or outline>` |
| **Usage** | `/docs:presentation` |

---

## Overview

Generates complete presentation outlines with content for each slide, speaker notes, and visual layout suggestions. Output is a structured markdown file that can be transferred to PowerPoint, Google Slides, or Keynote. Focuses on clear storytelling, logical flow, and audience-appropriate content.

## How It Works

```
User provides topic or brief
        │
        ▼
┌──────────────────────┐
│ Identify presentation │ ──→ pitch / update / training / keynote
│ type                  │
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Ask for context       │ ──→ audience, duration, key message
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Build narrative arc   │ ──→ opening → problem → solution → proof → CTA
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Generate slide deck   │ ──→ document-standards skill
└──────────────────────┘
        │
        ▼
┌──────────────────────┐
│ Save to file          │ ──→ file-conventions skill
└──────────────────────┘
```

## What You Can Provide

- A topic or title ("quarterly business review for leadership")
- A brief or outline with key points
- Data or metrics to include
- The audience and their level of knowledge
- Time constraint ("15-minute presentation")
- Tone preference ("formal", "conversational", "inspirational")

## Output Format

```markdown
# [Presentation Title]

**Date:** YYYY-MM-DD
**Presenter:** [Name]
**Audience:** [Target audience]
**Duration:** [X minutes]
**Slide Count:** [N slides]

---

## Slide 1: Title Slide

**Content:**
- Title: [Presentation Title]
- Subtitle: [Date | Presenter Name | Team/Company]

**Visual:** Company logo centered, clean background

**Speaker Notes:** Welcome the audience. Set expectations for the session — what they'll learn, how long it will take, and when to ask questions.

---

## Slide 2: Agenda

**Content:**
1. [Topic 1]
2. [Topic 2]
3. [Topic 3]
4. Q&A

**Visual:** Numbered list, simple layout

**Speaker Notes:** Walk through the agenda briefly. Highlight which section is most relevant to this audience.

---

## Slide 3: [Topic — Problem/Context]

**Content:**
- [Key statement or statistic]
- [Supporting point]
- [Supporting point]

**Visual:** [Suggestion — e.g., "Bar chart showing trend over 3 quarters" or "Single impactful number, large font"]

**Speaker Notes:** [What to say, transitions, emphasis points]

---

## Slide N: Key Takeaways

**Content:**
1. [Takeaway 1]
2. [Takeaway 2]
3. [Takeaway 3]

**Visual:** Numbered list with icons

**Speaker Notes:** Summarize the three things you want the audience to remember.

---

## Slide N+1: Next Steps / Call to Action

**Content:**
- [Action 1] — [Owner] by [Date]
- [Action 2] — [Owner] by [Date]

**Visual:** Checklist or timeline graphic

**Speaker Notes:** Be specific about what you're asking from the audience. End with a clear call to action.

---

## Slide N+2: Q&A

**Content:**
- "Questions?"
- Contact: [email/slack]

**Visual:** Minimal, clean slide

**Speaker Notes:** Open the floor. Have backup slides ready for anticipated questions.
```

## Presentation Types

### Business Update
```
/docs:presentation quarterly update for leadership
```
Structure: Context → Metrics → Wins → Challenges → Plan → Ask

### Pitch Deck
```
/docs:presentation pitch for investors
```
Structure: Problem → Solution → Market → Traction → Team → Ask

### Training/Workshop
```
/docs:presentation onboarding training for new engineers
```
Structure: Overview → Concepts → Demo → Practice → Resources

### Project Kickoff
```
/docs:presentation project kickoff for cross-functional team
```
Structure: Why → What → Who → When → How → Next Steps

## Slide Count Guidelines

| Duration | Recommended Slides |
|----------|-------------------|
| 5 minutes | 5-7 slides |
| 15 minutes | 10-12 slides |
| 30 minutes | 15-18 slides |
| 60 minutes | 20-25 slides |

Rule of thumb: 1-2 minutes per slide for standard presentations, faster for data-heavy decks.

## Tips

- Share the actual data/metrics and Claude will suggest the best chart type for each
- If you have a previous version of the deck, share it for consistency
- Specify if your company has a slide template or brand guidelines
- For executive audiences, lead with the conclusion and work backwards
- Add `--with-appendix` to include backup slides for anticipated questions
