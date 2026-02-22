# Route A: Sales & Revenue Operations

> Expand your setup to handle the full sales cycle -- from prospecting through close and follow-up.

## Who This Route Is For

- You're actively selling services and need to move faster
- You have a pipeline but follow-up is inconsistent
- You spend too much time on proposals and could template more of it
- You want Claude to handle the repetitive parts of your sales process

## What You'll Add

### New Skills

These skills are already included in the repo:

| Skill | File | Purpose |
|-------|------|---------|
| Proposal Generator | `skills/sales-ops/proposal-generator.md` | Draft proposals from discovery notes |
| Discovery Prep | `skills/sales-ops/discovery-prep.md` | Prepare for sales calls |
| Follow-Up Sequencer | `skills/sales-ops/follow-up-sequencer.md` | Plan multi-touch follow-ups |

### New Context Files to Create

Add these to your `projects/business-ops/context/` folder:

**1. Sales Playbook (`sales-playbook.md`)**

Document your sales process:
```markdown
## Sales Process
### Stage 1: Lead → Discovery
- How leads come in (channels)
- Qualification criteria before booking a call
- Standard response templates

### Stage 2: Discovery → Proposal
- Discovery call structure
- Key questions to always ask
- Qualification scorecard

### Stage 3: Proposal → Close
- Proposal template and standard sections
- Pricing rules and discount policies
- Common objections and responses

### Stage 4: Close → Onboard
- Contract/payment process
- Client onboarding steps
- Handoff from sales to delivery
```

**2. Pipeline Tracker (`pipeline.md`)**

A simple pipeline Claude can reference:
```markdown
## Active Pipeline

| Prospect | Stage | Value | Next Step | Follow-up Date | Notes |
|----------|-------|-------|-----------|----------------|-------|
| [Name]   | Discovery | $X | [Action] | [Date] | [Key context] |

## Recently Closed (Last 90 Days)
| Client | Value | Close Date | How They Found Us |
|--------|-------|------------|-------------------|

## Lost Deals (Last 90 Days)
| Prospect | Value | Reason Lost | Lesson |
|----------|-------|-------------|--------|
```

**3. Objection Library (`objections.md`)**

Common objections and your best responses:
```markdown
## Price Objections
### "That's more than we budgeted"
Response approach: [Your approach]
Example language: [What you'd say]

## Timing Objections
### "We're not ready yet"
Response approach: ...

## Competitor Objections
### "We're also talking to [competitor]"
Response approach: ...
```

### Updated Project Instructions

Add sales-specific guidance to your Business Ops PROJECT_INSTRUCTIONS.md:

```markdown
## Sales Support Functions

### When I bring a new prospect:
- Reference my sales playbook for the process
- Check pipeline for capacity before recommending pursuit
- Use discovery prep skill to prepare for calls

### When I need a proposal:
- Reference offers-and-pricing for standard packages
- Reference objection library for anticipated pushback
- Use proposal generator skill for drafting

### When I need follow-up help:
- Reference pipeline for context on where the prospect is
- Use follow-up sequencer skill for multi-touch plans
- Track follow-up dates and remind me of upcoming ones
```

## Setup Steps

1. **Create the context files** listed above (1-2 hours)
2. **Upload them** to your Business Ops project in Claude
3. **Update your PROJECT_INSTRUCTIONS.md** with the sales additions
4. **Test the workflow**: Bring a real prospect through the full cycle
   - Run Discovery Prep before a call
   - Use Context Loader after the call to capture notes
   - Run Proposal Generator to draft the proposal
   - Use Follow-Up Sequencer if they go quiet

## Example Use Cases

### Before a Discovery Call
1. Open Business Ops project
2. Paste Discovery Prep skill
3. Fill in what you know about the prospect
4. Get a prep sheet with tailored questions and qualification criteria

### After Sending a Proposal
1. Open Business Ops project
2. Paste Follow-Up Sequencer skill
3. Get a 4-touchpoint sequence with draft messages
4. Execute the sequence on schedule

### End of Week Pipeline Review
1. Open Business Ops project
2. Ask: "Review my pipeline. What follow-ups am I overdue on? Which deals should I prioritize this week?"
3. Claude references your pipeline tracker and sales playbook to give specific guidance

## Metrics to Track

Once this route is running, monitor:
- Pipeline value and velocity (are deals moving?)
- Proposal-to-close rate (are your proposals converting?)
- Average follow-up response rate (are your sequences working?)
- Time-to-proposal (are you getting proposals out faster?)

---

*This route is highest impact for founders who have demand but need to close more consistently.*
