# Client Brief Skill

> Structured client onboarding and context capture

## Purpose

Creates a comprehensive client brief when starting a new engagement. Captures everything needed for Claude to assist with client work effectively.

## When to Use

- When a prospect becomes a client (deal closed)
- At kickoff of any new project
- When taking over an existing client relationship
- When client context needs a major update

## The Skill

Copy the prompt below into your Business Ops or Client Work project:

---

### Prompt

```
I need to create a client brief for a new engagement. Help me structure and capture all relevant context.

## CLIENT BASICS

**Company name**: [Name]
**Industry/Space**: [What they do]
**Company stage**: [Startup / SMB / Enterprise / etc.]
**Size indicators**: [Revenue, employees, funding, customers—whatever's relevant]

**Primary contact**: [Name, role]
**Other stakeholders**: [Names and roles of others involved]

**How they found me**: [Referral / content / outbound / etc.]

---

## THE ENGAGEMENT

**Service/offer they bought**: [Which of your offers]
**Project scope summary**: [What you're doing in 1-2 sentences]
**Contract value**: $[Amount] [one-time / monthly / etc.]
**Timeline**: [Start date] → [End date or ongoing]
**Payment terms**: [How/when they pay]

---

## THEIR CONTEXT

**The problem they're solving**: [Why they hired you]
**What they've tried before**: [Previous attempts, if any]
**Definition of success**: [What does "done well" look like to them?]
**Constraints/limitations**: [Budget, time, resources, politics, etc.]
**Risks/concerns they've expressed**: [What they're worried about]

---

## RELATIONSHIP CONTEXT

**Communication preferences**: [Email / Slack / calls / frequency]
**Decision-making style**: [Fast / deliberate / committee / etc.]
**Working style notes**: [Anything relevant about how they operate]
**Relationship temperature**: [New/cold / warm / strong]

---

## DELIVERABLES & MILESTONES

**Key deliverables**:
1. [Deliverable 1]
2. [Deliverable 2]
3. [Deliverable 3]

**Milestones/checkpoints**:
- [Date]: [Milestone]
- [Date]: [Milestone]

---

Please help me by:
1. **Organize this** into a clean, scannable client brief format
2. **Identify gaps**: What important context am I missing?
3. **Flag risks**: Based on what I've shared, what should I watch out for?
4. **Create checklist**: What do I need to do in the first week?
5. **Draft kickoff agenda**: If I have a kickoff call, what should I cover?
```

---

## Example Output

(What Claude generates after you fill in the inputs)

---

## Client Brief: TechCorp

> Created: [DATE] | Last updated: [DATE]

### Overview

| Field | Value |
|-------|-------|
| Company | TechCorp (Series B SaaS, $4M ARR, 45 employees) |
| Contact | Sarah Chen, VP Customer Success |
| Engagement | Onboarding Audit + Implementation |
| Value | $18,000 (project) |
| Timeline | Jan 15 - Mar 15, 2024 |

### The Problem

TechCorp is experiencing 8% monthly churn, concentrated in the first 90 days after signup. They've tried adding more onboarding emails and a product tour, but metrics haven't improved. They need systematic diagnosis and implementation support.

### Success Definition

Primary: Reduce first-90-day churn from 8% to under 5%
Secondary: Establish repeatable onboarding process they can maintain

### Key Deliverables

1. **Onboarding Audit Report** (Week 2) - Current state analysis, friction mapping, recommendations
2. **Redesigned Onboarding Flow** (Week 4) - New sequence with copy, triggers, and success metrics
3. **Implementation Support** (Weeks 5-8) - Work with their team to deploy changes
4. **Results Review** (Week 8) - Measure impact, document learnings, handoff

### Stakeholders

| Name | Role | Notes |
|------|------|-------|
| Sarah Chen | VP Customer Success | Primary contact, champion, day-to-day |
| Mike Torres | CEO | Executive sponsor, wants weekly updates |
| Priya Patel | Product Lead | Key collaborator for implementation |

### Working Relationship

- **Communication**: Slack for quick questions, weekly email updates to Mike, bi-weekly calls with Sarah
- **Decision style**: Sarah can approve tactical decisions; strategic changes need Mike's nod
- **Style notes**: Data-driven, appreciate being shown the numbers. Sarah is collaborative; Mike is time-constrained, wants executive summaries.

### Risks to Watch

🚩 **Implementation dependencies**: Need Product team bandwidth; Priya is stretched
🚩 **Measurement challenge**: Their analytics setup may not capture what we need
🚩 **Scope creep risk**: "While you're in there..." requests likely from Sarah
🚩 **Timeline pressure**: Mike mentioned board meeting in April, may push for faster results

### First Week Checklist

- [ ] Send kickoff meeting agenda to Sarah
- [ ] Request analytics access and current onboarding metrics
- [ ] Get existing onboarding flow documentation
- [ ] Identify 3-5 customers to interview (recently churned + successful)
- [ ] Set up shared Slack channel
- [ ] Send first weekly update template to establish rhythm

### Kickoff Call Agenda (60 min)

1. **Introductions & working rhythm** (10 min)
2. **Their perspective on the problem** (15 min)
3. **Review scope and deliverables** (10 min)
4. **Access and resources needed** (10 min)
5. **Communication and check-in cadence** (5 min)
6. **Questions and concerns** (10 min)

---

### Gaps Identified

**Things to clarify:**
- What analytics tool do they use? Do they have event-level data?
- Who owns the onboarding emails currently? Marketing or Product?
- Is there budget for tools if we recommend new software?
- What does their customer success handoff process look like?

---

## Tips

- Fill this out within 24 hours of closing the deal while context is fresh
- Share relevant portions with your client to confirm alignment
- Update the brief when significant things change
- Keep a copy in your Client Work project for Claude to reference

---

*Create a brief for every client to ensure consistent, informed support.*
