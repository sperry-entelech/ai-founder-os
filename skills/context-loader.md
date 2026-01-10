# Context Loader Skill

> A skill for structured intake of new business context

## Purpose

Takes raw information (from calls, meetings, decisions, or new developments) and formats it cleanly for adding to your context files. Prevents context files from getting bloated with unstructured dump.

## When to Use

- After discovery calls with new prospects
- After client meetings with key decisions
- When something significant changes in your business
- When you learn something that should be persistent context
- After making a strategic decision

## The Skill

Copy the prompt below and paste it into any conversation when you need to process new information:

---

### Prompt

```
I need to add new context to my business files. Help me process and format this information.

**Source of information**: [call / meeting / decision / observation / other]

**Raw information**:
[Paste or describe the new information here]

**Which context file(s) this relates to**:
[business-snapshot / offers-and-pricing / active-clients / other]

---

Please help me by:

1. **Extract key facts**: Pull out the concrete, factual information that should be recorded
2. **Identify implications**: What does this mean for priorities, decisions, or strategy?
3. **Format for context file**: Structure this in a format matching my context file templates
4. **Flag what to remove**: If this replaces existing context, identify what to update/remove
5. **Suggest placement**: Where exactly in the context file should this go?

Keep the output concise—context files should stay lean. Only include information that I'll actually reference in future conversations.
```

---

## Example Usage

**Input**:
```
Source: Discovery call
Raw information:
Had a call with Sarah from TechCorp. They're a Series B startup, 45 employees,
doing $4M ARR. They have a churn problem - losing 8% monthly, mostly in first
90 days. She's the VP of Customer Success, reports to CEO. Timeline is urgent,
they want to start in 2 weeks. Budget is $15-20k for a project.
Context file: active-clients
```

**Output Claude generates**:

### Extracted Key Facts
- Company: TechCorp (Series B, 45 employees, $4M ARR)
- Contact: Sarah, VP Customer Success (reports to CEO)
- Problem: 8% monthly churn, concentrated in first 90 days
- Budget: $15-20k
- Timeline: Urgent, wants to start in 2 weeks

### Implications
- Fits your onboarding optimization offer well
- Budget aligns with your pricing
- Timeline is tight but doable
- VP-level = decision maker but may need CEO approval

### Formatted for Context File (Pipeline section)

```markdown
| TechCorp | Onboarding Audit | Discovery | $15-20k | Send proposal | [DATE+2] |
```

### Detailed Client Brief (if moved to active)

```markdown
### TechCorp

**Engagement**: Onboarding Audit + Implementation

**Status**: Prospect - Proposal Stage

**Value**: $15-20k (project)

**Key Contact**: Sarah, VP Customer Success
- Reports to: CEO
- Decision process: Likely needs CEO sign-off

**Project Summary**: Reduce early-stage churn (currently 8% monthly,
mostly first 90 days) through onboarding optimization

**Notes**:
- Series B, 45 employees, $4M ARR
- Urgent timeline (wants to start in 2 weeks)
- Good fit for core offer
```

---

## Tips

- Be specific about which context file the information relates to
- Include raw notes even if messy—the skill will structure them
- Mention if this replaces or updates existing information
- For client conversations, capture the emotional/relationship context too

---

*Use after any significant information intake to keep context files clean and useful.*
