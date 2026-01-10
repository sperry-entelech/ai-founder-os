# Decision Filter Skill

> Quick framework for evaluating opportunities

## Purpose

Provides a structured GO/NO-GO evaluation for opportunities, requests, and decisions. Prevents saying yes to things that look good but don't fit.

## When to Use

- New client/project opportunity appears
- Someone asks you to do something outside your normal work
- You're considering a new initiative or pivot
- You're debating whether to pursue a partnership
- Any time you're tempted to say "yes" but feel uncertain

## The Skill

Copy the prompt below and paste it into a conversation (ideally in Command Center):

---

### Prompt

```
I need to evaluate an opportunity using the Decision Filter framework.

**The Opportunity**:
[Describe what you're considering]

**Initial Gut Reaction**: [Excited / Neutral / Hesitant / Dreading]

---

Please run this through the Decision Filter:

## 1. ALIGNMENT CHECK
- Does this fit my current stated priorities? (Reference my business context)
- Does this serve my ideal customer profile?
- Does this strengthen or dilute my positioning?

## 2. EFFORT/REWARD ANALYSIS
- Estimated time/energy investment: [your guess]
- Potential upside (revenue, learning, relationships, positioning)
- Confidence level in that upside (1-10)
- What's the realistic expected value?

## 3. OPPORTUNITY COST
- What won't I do if I do this?
- What current priority does this displace?
- Is there a better use of this time/energy?

## 4. RED FLAG SCAN
- What could go wrong?
- Are there warning signs I might be ignoring?
- Have I done something similar before? How did it go?

## 5. REVERSIBILITY
- How reversible is this decision?
- What's the cost of being wrong?
- Can I test this with a smaller commitment first?

---

Based on this analysis, give me:
1. **GO / MAYBE / NO-GO** verdict with confidence level
2. **Key factor**: The single most important consideration
3. **If GO**: What's the immediate next action?
4. **If NO-GO**: A script for declining gracefully
5. **If MAYBE**: What additional information would clarify the decision?
```

---

## Example Usage

**Input**:
```
The Opportunity: A startup founder reached out wanting me to advise their
company part-time (5 hrs/week) in exchange for 0.5% equity. They're
pre-revenue but have raised a seed round. It's in an industry I find
interesting but don't have deep expertise in.

Initial Gut Reaction: Excited but hesitant
```

**Output Claude generates**:

### 1. ALIGNMENT CHECK

❌ **Priority Fit**: Your current priority is reaching $20k/month. Advisory equity doesn't contribute to that in the short term.

⚠️ **ICP Fit**: Pre-revenue startup is outside your stated ICP (B2B SaaS $1-10M ARR).

⚠️ **Positioning**: Could dilute your positioning as an onboarding specialist—this is general advisory.

### 2. EFFORT/REWARD ANALYSIS

- **Investment**: 5 hrs/week = 20 hrs/month = $3-4k opportunity cost at your rates
- **Upside**: 0.5% of a pre-revenue startup. Expected value calculation:
  - 90% chance → $0 (most startups fail)
  - 10% chance → $50k-500k (if successful exit in 5-7 years)
  - Expected value: $5k-50k, realized in 5-7 years
- **Confidence**: 3/10 (early stage, unknown team strength, outside your expertise)

### 3. OPPORTUNITY COST

- **Displaces**: 20 hrs/month of client work ($3-4k) or business development
- **Priority impact**: Delays your $20k/month goal by splitting focus
- **Better use**: That time could acquire 1-2 new paying clients

### 4. RED FLAG SCAN

🚩 They're pre-revenue (high failure risk)
🚩 Outside your expertise (limited value-add = limited leverage)
🚩 "Interesting" ≠ strategic (emotional decision risk)
🚩 Equity deals often expand beyond stated hours

### 5. REVERSIBILITY

- Advisory relationships are somewhat reversible but awkward to exit
- Equity vesting usually requires 1-year commitment minimum
- Could negotiate a shorter trial period

---

## VERDICT: **NO-GO** (Confidence: 8/10)

### Key Factor
The opportunity cost kills it. 20 hrs/month toward your actual goal (paying clients) has higher expected value than speculative equity in a pre-revenue startup outside your expertise.

### Decline Script

> "Thanks for thinking of me—the space you're in is genuinely interesting. Right now I'm fully focused on my consulting practice and can't give advisory the attention it deserves. If you're ever looking for help specifically on customer onboarding once you have paying users, I'd love to chat then. Wishing you the best with the raise and launch!"

---

## Variations

**Quick Filter** (for smaller decisions):
```
Quick filter this: [decision]
Just give me: Alignment (Y/N), Effort/Reward ratio, Top risk, GO/NO-GO
```

**Pre-Call Filter** (before discovery calls):
```
Filter this opportunity before I get on the call:
[Brief description of who/what]
Should I take this call? What should I listen for to validate fit?
```

---

*Use this before saying yes to anything that requires meaningful time or commitment.*
