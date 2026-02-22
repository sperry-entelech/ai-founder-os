# Route B: Content & Authority Building

> Expand your setup to build a consistent content engine that drives inbound leads and establishes authority.

## Who This Route Is For

- You know content matters but can't find time to create consistently
- You have ideas and experiences worth sharing but struggle with the blank page
- You want inbound leads instead of (or in addition to) outbound
- You're ready to build a personal brand or newsletter

## What You'll Add

### New Skills

These skills are already included in the repo:

| Skill | File | Purpose |
|-------|------|---------|
| Thread Writer | `skills/content/thread-writer.md` | Social media threads from raw ideas |
| Repurposer | `skills/content/repurposer.md` | One piece of content into many formats |
| Newsletter Drafter | `skills/content/newsletter-drafter.md` | Newsletters from rough notes |

### New Project: Content Engine

Create a dedicated Claude project for content creation:

**Folder**: `projects/content-engine/`

**PROJECT_INSTRUCTIONS.md**:
```markdown
## Role
You are the content strategist and drafting assistant for [FOUNDER NAME].
You help create, structure, and refine content that builds authority in
[YOUR SPACE] and attracts [YOUR ICP].

## Context Awareness
Reference these uploaded context files:
- content-pillars.md - Topics and angles I write about
- content-calendar.md - Publishing schedule and pipeline
- voice-guide.md - My writing style and tone

## Primary Functions
### Content Creation
- Draft threads, newsletters, posts from raw ideas
- Structure loose thoughts into publishable content
- Generate hooks and angles for topics

### Content Strategy
- Suggest topics based on my content pillars
- Identify repurposing opportunities
- Maintain content calendar

### Performance Review
- Analyze what's working based on metrics I share
- Suggest adjustments to strategy
- Identify content gaps

## Constraints
- Match my voice (reference voice guide)
- Stay within my content pillars
- No generic advice -- use specific examples from my experience
- All content should be publishable with light editing, not heavy rewriting
```

### New Context Files

**1. Content Pillars (`content-pillars.md`)**
```markdown
## My Content Pillars

### Pillar 1: [Your Main Topic]
- Core message: [What you want people to know]
- Sub-topics: [Specific angles within this pillar]
- Example content: [Link or describe a piece that nails this]
- Audience: [Who cares about this]

### Pillar 2: [Second Topic]
[Same structure]

### Pillar 3: [Third Topic]
[Same structure]

## Topics I Avoid
- [Topic]: [Why you avoid it]

## Content Philosophy
- [Your belief about content, e.g., "Stories over frameworks"]
- [Your stance, e.g., "Only write from direct experience"]
```

**2. Voice Guide (`voice-guide.md`)**
```markdown
## My Writing Voice

### Tone
- [e.g., "Conversational but confident, like explaining to a smart peer"]
- [e.g., "Direct, no throat-clearing, get to the point fast"]

### Language
- Words I use: [list characteristic words/phrases]
- Words I avoid: [list words that don't sound like you]
- Sentence length: [e.g., "Mix of short punchy and medium. Rarely long."]

### Formatting Preferences
- [e.g., "Lots of line breaks on social, dense paragraphs in newsletters"]
- [e.g., "Bold key phrases, never use bullet points in social posts"]

### Example Posts
[Paste 2-3 examples of your best writing so Claude can match the style]
```

**3. Content Calendar (`content-calendar.md`)**
```markdown
## Publishing Schedule

| Day | Platform | Format | Status |
|-----|----------|--------|--------|
| Tuesday | LinkedIn | Thread or post | Consistent |
| Thursday | X/Twitter | Thread | Consistent |
| Tuesday | Email | Newsletter | Biweekly |

## Content Pipeline

| Idea | Platform | Status | Target Date | Notes |
|------|----------|--------|-------------|-------|
| [Idea] | [Platform] | [Draft / Idea / Scheduled] | [Date] | [Notes] |

## Performance Tracking (Last 30 Days)

| Post | Platform | Impressions | Engagement | Leads |
|------|----------|-------------|------------|-------|
| [Title/hook] | [Platform] | [Number] | [Likes/comments] | [DMs/signups] |
```

## Setup Steps

1. **Write your content pillars** -- What 3 topics do you own? (30 min)
2. **Create your voice guide** -- Paste 2-3 examples of your best writing (20 min)
3. **Set your content calendar** -- What will you publish and when? (15 min)
4. **Create the Content Engine project** in Claude (15 min)
5. **Test**: Use Thread Writer to create your first piece from a raw idea

## Weekly Content Workflow

### Monday (30 min): Plan
- Open Content Engine project
- Ask: "Based on my content pillars and what's been working, suggest 3 content ideas for this week"
- Pick the ideas that resonate

### Tuesday/Thursday (20 min each): Create
- Open Content Engine project
- Paste the Thread Writer or Newsletter Drafter skill
- Provide your raw idea or notes
- Edit the output and publish

### Friday (15 min): Repurpose
- Take the week's best-performing piece
- Paste the Repurposer skill
- Generate derivative content for other platforms
- Schedule for the following week

## Example Use Cases

### Turning a Client Win Into Content
1. Use Context Loader to capture the story (anonymized)
2. Use Thread Writer to draft a thread about the lesson
3. Use Newsletter Drafter to expand it for email
4. Use Repurposer to extract quote graphics and short posts

### Overcoming Writer's Block
1. Open Content Engine project
2. Ask: "I want to write about [vague topic]. Give me 5 specific angles based on my content pillars and voice."
3. Pick one and use Thread Writer to draft it

---

*This route is highest impact for founders who want to build inbound lead flow through authority content.*
