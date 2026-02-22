# Output Templater

> Formats Claude's output into common business deliverables

## Purpose

Transforms Claude's raw output into polished, copy-paste-ready formats for emails, proposal sections, meeting agendas, status updates, and other recurring deliverables. Eliminates the "reformat this" back-and-forth.

## When to Use

- Drafting a client email and want it ready to send
- Writing a proposal section that matches your style
- Creating a meeting agenda for an upcoming call
- Preparing a status update for clients or stakeholders
- Formatting any output that goes to someone outside your head

## The Skill

Copy the prompt below and paste it into any conversation:

---

### Prompt

```
I need you to format output using a specific template. Select the template type and I'll provide the content.

**Template Type**: [Choose one below]
**Recipient/Audience**: [Who will read this]
**Tone**: [Professional / Casual-professional / Warm / Direct]
**Any special instructions**: [Optional]

---

## TEMPLATE OPTIONS:

### EMAIL DRAFT
Format as a ready-to-send email with:
- Subject line (compelling, under 60 characters)
- Opening that gets to the point in the first sentence
- Body organized with short paragraphs (2-3 sentences max)
- Clear call to action
- Professional sign-off
- [No fluff, no "I hope this finds you well"]

### PROPOSAL SECTION
Format as a proposal section with:
- Section heading
- Problem statement (their words, not consultant-speak)
- Proposed approach (clear, numbered steps)
- What's included / not included
- Timeline
- Investment (price positioned as value)
- Next steps

### MEETING AGENDA
Format as a meeting agenda with:
- Meeting title and duration
- Attendees
- Pre-meeting prep (what to review beforehand)
- Agenda items with time allocations
- Discussion questions for each item
- Parking lot section for off-topic items
- Action items template

### STATUS UPDATE
Format as a client-facing status update with:
- Period covered
- Headline summary (1 sentence)
- Completed this period (bullet list)
- In progress (with % or status)
- Blocked / needs input
- Next period plan
- Key metrics or results (if applicable)

### EXECUTIVE SUMMARY
Format as an executive summary with:
- Bottom-line-up-front (1-2 sentences)
- Key findings or recommendations (3-5 bullets)
- Supporting detail (brief)
- Recommended next steps
- Decision needed (if applicable)

### SOW / SCOPE DOCUMENT
Format as a scope of work with:
- Project overview
- Objectives
- Scope (in / out)
- Deliverables with acceptance criteria
- Timeline and milestones
- Assumptions and dependencies
- Change management process

---

**My content to format**:
[Paste your raw content, notes, or bullet points here]
```

---

## Example Usage

**Input**:
```
Template Type: EMAIL DRAFT
Recipient: Client who hasn't responded to proposal in 5 days
Tone: Casual-professional
Special instructions: Don't be pushy, give them an easy out

Content: Need to follow up with Sarah at TechCorp about the $18k onboarding
audit proposal I sent last Tuesday. She seemed excited on the call but has
gone quiet. Want to nudge without being annoying.
```

**Output Claude generates**:

---

**Subject**: Quick check-in on the onboarding project

Hi Sarah,

Wanted to circle back on the onboarding audit proposal from last week. I know things get buried -- no worries if you haven't had a chance to review yet.

If it's helpful, I'm happy to jump on a 15-minute call to walk through anything or answer questions. And if the timing isn't right, just let me know -- I'd rather know where things stand than wonder.

Either way, the proposal doesn't expire. Whenever you're ready.

Best,
[Your name]

---

## Variations

**Quick Email** (skip the full template):
```
Draft a [tone] email to [recipient] about [topic].
Key points: [bullets]
Keep it under [X] sentences. Include a clear CTA.
```

**Batch Formatting** (multiple outputs at once):
```
Format these 3 items using the templates indicated:
1. [EMAIL] Follow-up to [person] about [topic]
2. [STATUS UPDATE] This week's progress on [project]
3. [AGENDA] Tomorrow's call with [client]

Raw notes for each:
1. [notes]
2. [notes]
3. [notes]
```

**Style Matching** (match a previous example):
```
Here's an example of my writing style: [paste example]
Now format this new content to match that style: [paste content]
Template type: [type]
```

---

## Tips

- Keep a "swipe file" of outputs you liked and reference them for style matching
- The STATUS UPDATE template works well as a weekly ritual
- For proposals, always customize the problem statement to use the client's own language
- When in doubt about tone, err toward "casual-professional" -- it reads as confident

---

*Use this whenever Claude's output needs to go directly to someone else.*
