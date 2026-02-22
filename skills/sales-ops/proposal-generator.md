# Proposal Generator

> Drafts client proposals using your offers, pricing, and prospect context

## Purpose

Takes discovery call notes or prospect information and generates a complete, ready-to-customize proposal that references your actual offers and pricing. No more starting from a blank page.

## When to Use

- After a discovery call when you need to send a proposal
- When a warm lead asks "what would this look like?"
- When customizing your standard offer for a specific prospect
- When you need to draft a proposal quickly between calls

## The Skill

Copy the prompt below into your Business Ops project:

---

### Prompt

```
I need to draft a proposal for a prospect. Use my uploaded offers and pricing context to create this.

## PROSPECT INFO

**Company**: [Name]
**Contact**: [Name, title]
**Company context**: [Size, stage, industry, relevant details]
**How they found us**: [Referral / content / outbound / inbound]

## THEIR SITUATION

**Problem they described**: [In their words, what's the challenge]
**What they've tried**: [Previous solutions or attempts]
**What success looks like to them**: [Their stated goal]
**Timeline urgency**: [ASAP / This quarter / Exploring / No rush]
**Budget signals**: [Any mentions of budget, past spend, or price sensitivity]

## PROPOSAL PARAMETERS

**Which offer fits**: [Reference your offer name from offers-and-pricing context]
**Customizations needed**: [Any scope adjustments for this prospect]
**Pricing approach**: [Standard / Custom quote / Discount reason]

---

Please generate a complete proposal with these sections:

1. **Opening** -- Reference their specific situation (not generic). Show you listened.
2. **The Problem** -- Frame their challenge in a way that shows you understand it deeply. Use their language.
3. **Our Approach** -- How you'll solve it, with clear phases or steps. Reference your offer but customize for their context.
4. **What's Included** -- Specific deliverables with brief descriptions
5. **What's Not Included** -- Set boundaries clearly but diplomatically
6. **Timeline** -- Realistic timeline with milestones
7. **Investment** -- Price positioned as investment with clear payment terms
8. **Why Us** -- 2-3 reasons you're the right fit (draw from your positioning, not generic claims)
9. **Next Steps** -- Make it dead simple to say yes

Format the proposal so I can copy it directly into my proposal template or email.
```

---

## Example Usage

**Input**:
```
Company: GrowthMetrics (Series A, B2B analytics SaaS, $3M ARR, 25 employees)
Contact: David Chen, Head of Growth
How they found us: Referral from Sarah at TechCorp
Problem: Users sign up for free trial but only 12% convert to paid. They've
built features but activation is the bottleneck. David thinks the onboarding
flow is the issue but isn't sure where the drop-off happens.
Success: Get trial-to-paid above 20% within 90 days
Timeline: Want to start next month
Budget: "We've set aside budget for this" -- no specific number mentioned
Offer: Onboarding Audit + Implementation ($15-18k)
Customizations: May need extra analytics setup work since their tracking is weak
```

**What Claude generates**: A complete proposal with GrowthMetrics-specific language, referencing TechCorp as a relevant case study, pricing at $18k (higher end due to analytics work), with a 8-week timeline broken into phases.

---

## Tips

- Run this in your Business Ops project so Claude has access to your offers and pricing context
- The more specific your discovery notes, the more personalized the proposal
- Always edit the output -- Claude gets you 80% there, you add the 20% that makes it yours
- If the prospect mentioned a competitor or alternative, address it in the "Why Us" section
- Save strong proposals back as examples for future reference

---

*Use immediately after discovery calls while the conversation is still fresh.*
