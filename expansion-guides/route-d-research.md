# Route D: Research & Strategic Intelligence

> Expand your setup to systematically gather, analyze, and act on market intelligence and strategic research.

## Who This Route Is For

- You make strategic decisions based on market trends and competitive dynamics
- You need to stay informed about your industry without spending hours reading
- You evaluate new markets, partnerships, or pivots regularly
- You want a structured way to capture and synthesize what you learn

## What You'll Add

### New Skills

These skills are already included in the repo:

| Skill | File | Purpose |
|-------|------|---------|
| Market Scanner | `skills/research/market-scanner.md` | Structured market opportunity analysis |
| Competitor Analyst | `skills/research/competitor-analyst.md` | Competitive intelligence |
| Synthesis Engine | `skills/research/synthesis-engine.md` | Turn multiple inputs into insight |

### Enhanced Learning Alpha Project

Upgrade your Learning Alpha project with research-specific context:

**New Context Files** for `projects/learning-alpha/context/`:

**1. Market Intelligence (`market-intelligence.md`)**
```markdown
## Market Map

### My Market
- **Market definition**: [What market you operate in]
- **Market size**: [Estimated size and growth]
- **Key segments**: [Sub-markets or niches within your space]

### Trends Tracker
| Trend | Direction | Impact on Us | Source | Date Noted |
|-------|-----------|-------------|--------|------------|
| [Trend] | [Growing/Declining/Shifting] | [High/Med/Low] | [Where you saw it] | [Date] |

### Signal Log
Recent observations that might indicate market shifts:
- [Date]: [Signal] -- [What it might mean]
- [Date]: [Signal] -- [What it might mean]

### Opportunities Identified
| Opportunity | Source | Fit Score | Status | Next Step |
|-------------|--------|-----------|--------|-----------|
| [Opportunity] | [Market scan / observation] | [1-10] | [Exploring / Pursuing / Passed] | [Action] |
```

**2. Competitive Landscape (`competitive-landscape.md`)**
```markdown
## Competitive Map

### Direct Competitors
| Competitor | Positioning | Price Range | Strengths | Weaknesses |
|-----------|-------------|-------------|-----------|------------|
| [Name] | [How they position] | [$X-$Y] | [What they do well] | [Where they fall short] |

### Indirect Competitors
| Alternative | How They Compete | Threat Level |
|-------------|-----------------|--------------|
| [Name/Category] | [How they solve the same problem differently] | [High/Med/Low] |

### Our Differentiation
- **vs. [Competitor 1]**: [How we're different and better for our ICP]
- **vs. [Competitor 2]**: [How we're different and better for our ICP]

### Competitive Intel Log
- [Date]: [What you learned about a competitor] -- [Source]
```

**3. Research Queue (`research-queue.md`)**
```markdown
## Active Research

### [Research Topic 1]
- **Question**: [What you're trying to answer]
- **Why it matters**: [Decision this informs]
- **Deadline**: [When you need an answer]
- **Sources consulted**: [What you've looked at so far]
- **Current thinking**: [Where you are in the analysis]

### [Research Topic 2]
[Same structure]

## Research Backlog
| Topic | Priority | Trigger |
|-------|----------|---------|
| [Topic] | [High/Med/Low] | [What would make this urgent] |

## Completed Research (Last 90 Days)
| Topic | Key Finding | Decision Made | Date |
|-------|-------------|---------------|------|
| [Topic] | [What you concluded] | [What you decided] | [Date] |
```

### Updated Project Instructions

Add research-specific guidance to your Learning Alpha PROJECT_INSTRUCTIONS.md:

```markdown
## Research Functions

### Market Scanning
- Reference market-intelligence.md for current landscape understanding
- When I ask about market trends, check the trends tracker first
- Surface connections between new information and existing signals

### Competitive Analysis
- Reference competitive-landscape.md before analyzing competitors
- Update my competitive map when new intel surfaces
- Flag when competitor moves affect our positioning

### Research Synthesis
- Connect new research to existing frameworks (reference frameworks.md)
- Identify when research findings should change our strategy
- Keep the research queue updated with completed items
```

## Setup Steps

1. **Create market intelligence file** -- Document your current market understanding (45 min)
2. **Map your competitors** -- Fill out the competitive landscape (30 min)
3. **Set up research queue** -- List the strategic questions you need answered (15 min)
4. **Update Learning Alpha project** instructions and upload new context files
5. **Run your first Market Scan** on a topic you've been wondering about

## Research Workflow

### Monthly Market Scan (60 min)
1. Open Learning Alpha project
2. Use Market Scanner skill on your primary market
3. Update market-intelligence.md with new trends and signals
4. Use Decision Filter if any opportunities emerge

### Quarterly Competitive Review (90 min)
1. Open Learning Alpha project
2. Run Competitor Analyst on each direct competitor
3. Update competitive-landscape.md
4. Identify positioning adjustments needed
5. Feed findings into Command Center for strategic decisions

### Ad-Hoc Research (as needed)
1. Something comes up -- a market signal, a competitor move, a client question
2. Use Market Scanner or Competitor Analyst for quick analysis
3. Use Synthesis Engine if you have multiple inputs to process
4. Log findings in the appropriate context file

## Example Use Cases

### "Should We Enter This Adjacent Market?"
1. Market Scanner: Analyze the market size, players, and demand
2. Competitor Analyst: Who's already there and how are they positioned?
3. Synthesis Engine: Combine market data + competitive data + your capabilities
4. Decision Filter: GO/NO-GO on entering

### "A Competitor Just Raised Funding"
1. Competitor Analyst: Quick analysis of what this means
2. Update competitive-landscape.md with the new information
3. Ask Claude in Command Center: "Given this competitor's funding, should we adjust our positioning or accelerate anything?"

### "Quarterly Strategic Review"
1. Synthesis Engine: Combine all market intel, competitive data, and business results from the quarter
2. Identify patterns and shifts
3. Update priorities in business-snapshot.md
4. Plan next quarter's research agenda

---

*This route is highest impact for founders who make strategic bets and need intelligence to make them wisely.*
