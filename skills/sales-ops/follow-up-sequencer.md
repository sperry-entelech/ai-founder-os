# Follow-Up Sequencer

> Plans and drafts multi-touch follow-up sequences for prospects and clients

## Purpose

Creates a complete follow-up plan with draft messages for each touchpoint. Handles the most common follow-up scenarios: post-discovery, post-proposal, re-engagement, and post-delivery. Stops you from either ghosting prospects or being annoying.

## When to Use

- After sending a proposal with no response
- After a discovery call to maintain momentum
- When re-engaging a prospect who went cold
- After project completion to stay top-of-mind
- Any time you need a structured communication cadence

## The Skill

Copy the prompt below into your Business Ops project:

---

### Prompt

```
I need a follow-up sequence. Help me plan the touchpoints and draft each message.

## FOLLOW-UP CONTEXT

**Scenario**: [Choose one]
- Post-discovery (call went well, need to keep momentum)
- Post-proposal (sent proposal, waiting for response)
- Gone cold (prospect stopped responding)
- Post-delivery (project completed, want to maintain relationship)
- Re-engagement (haven't talked in a while, want to reconnect)

**Who**: [Name, company, role]
**Last interaction**: [What happened and when]
**Relationship status**: [New / Warm / Strong / Cold]
**What I want**: [The outcome I'm aiming for]
**Constraints**: [Don't be pushy / They mentioned timeline / etc.]

---

Please create a follow-up sequence:

### SEQUENCE OVERVIEW
- Number of touchpoints
- Spacing between each (days)
- Escalation strategy
- When to stop and move on

### TOUCHPOINT DRAFTS
For each touchpoint, provide:
1. **Timing**: When to send (days after last interaction)
2. **Channel**: Email / LinkedIn / Text / Call
3. **Purpose**: What this touchpoint accomplishes
4. **Draft message**: Ready to copy and customize
5. **Subject line**: For emails

### EXIT STRATEGY
- What to do if they respond positively
- What to do if they respond negatively
- What to do if no response after the full sequence
- How to leave the door open
```

---

## Example Usage

**Input**:
```
Scenario: Post-proposal (sent 4 days ago, no response)
Who: David Chen, Head of Growth at GrowthMetrics
Last interaction: Sent $18k onboarding audit proposal on Monday
Relationship: Warm (good discovery call, referral from existing client)
What I want: Get a response -- either move forward or understand objections
Constraints: Referred by Sarah at TechCorp, don't want to seem desperate
```

**Output Claude generates**:

### Sequence Overview
- 4 touchpoints over 14 days
- Spacing: Day 5, Day 8, Day 12, Day 14
- Strategy: Value-first, not "just checking in"
- Stop after touchpoint 4 if no response

### Touchpoint 1 (Day 5 -- Tomorrow)

**Channel**: Email
**Purpose**: Add value, create easy reason to respond
**Subject**: Quick thought on your trial conversion data

Draft:
> Hi David,
>
> Was thinking about our conversation and had an idea. You mentioned your analytics tracking is limited -- one quick win before any formal engagement would be to check if you're tracking the "aha moment" event. Most B2B SaaS products have one action that correlates with conversion. If you can identify yours, it often reveals exactly where the drop-off happens.
>
> Happy to point you in the right direction on that if it's helpful.
>
> Also, let me know if you have any questions on the proposal -- happy to jump on a quick call.
>
> Best,
> [Name]

### Touchpoint 2 (Day 8)

**Channel**: LinkedIn message
**Purpose**: Different channel, lighter touch

Draft:
> Hey David -- sent you a note earlier this week about tracking aha moments for trial conversion. Thought it might be useful regardless of whether we work together. Let me know if you want to chat through it.

### Touchpoint 3 (Day 12)

**Channel**: Email
**Purpose**: Direct ask with easy out

Draft:
> Hi David,
>
> Want to make sure the proposal didn't get buried. I know things move fast at your stage.
>
> Would any of these help move things forward?
> - Quick call to walk through the proposal (15 min)
> - Adjusted scope if the full audit isn't the right starting point
> - Different timing if next month works better
>
> And if the timing just isn't right, no worries at all -- just let me know and I'll follow up down the road.
>
> Best,
> [Name]

### Touchpoint 4 (Day 14)

**Channel**: Email
**Purpose**: Graceful close, leave door open

Draft:
> Hi David,
>
> I'll assume the timing isn't right and take this off your plate. No need to respond.
>
> If onboarding conversion becomes a priority again, I'm here. Sarah at TechCorp can vouch for the results.
>
> Wishing you and the GrowthMetrics team a strong quarter.
>
> [Name]

---

## Quick Variations

**Single Follow-Up** (just need one message):
```
Draft a follow-up email to [name] at [company].
Context: [what happened last]
Goal: [what I want]
Tone: [professional / warm / direct]
Keep it under 5 sentences.
```

**Nurture Sequence** (long-term, low-touch):
```
Create a 6-month nurture plan for [name/company].
They're not ready to buy now but could be in [timeframe].
Monthly touchpoints. Mix of value-add content and light check-ins.
No hard sells. Goal: stay top-of-mind.
```

---

## Tips

- Always lead with value, never with "just checking in"
- Match the channel to the relationship (LinkedIn for newer, email for established)
- After touchpoint 3-4 with no response, they're a no -- respect it and move on
- Save sequences that work well as templates for future prospects
- The "graceful exit" email often gets the most responses

---

*Use this for every prospect in your pipeline to maintain consistent follow-up.*
