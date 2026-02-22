# Setup Guide

Complete walkthrough for setting up your AI Founder OS. Estimated time: 1-2 hours.

---

## Prerequisites

- Claude Pro subscription ($20/month)
- This repository cloned locally
- 1-2 hours of focused time

---

## Phase 1: Customize Your Context Files (45-60 min)

Context files are the foundation. Claude references these to understand your business without you re-explaining everything.

### Step 1.1: Business Snapshot

Navigate to `projects/business-ops/context/`

1. Copy `business-snapshot-template.md` to `business-snapshot.md`
2. Fill in each section:
   - **Business Identity**: Name, what you do, who you serve
   - **Current Phase**: Where you are in the business journey
   - **Key Metrics**: Numbers that matter (revenue, clients, etc.)
   - **Active Priorities**: Top 3 things you're focused on
3. See `examples/example-business-snapshot.md` for a filled-out reference

**Tip**: Don't overthink it. You can always update later. Rough and honest beats polished and vague.

### Step 1.2: Offers & Pricing

1. Copy `offers-and-pricing-template.md` to `offers-and-pricing.md`
2. Document your current offerings:
   - Service/product names and price points
   - What's included and excluded
   - Ideal customer for each offer
   - Your sales process and payment terms

### Step 1.3: Active Clients

1. Copy `active-clients-template.md` to `active-clients.md`
2. Add current clients:
   - Client name and engagement type
   - Key contacts and communication preferences
   - Current status and next steps
   - Pipeline/prospects at the bottom

### Step 1.4: Learning Context (Optional)

If you want a Learning Alpha project:
1. Navigate to `projects/learning-alpha/context/`
2. Copy `resources-template.md` and `frameworks-template.md`
3. Fill in what you're currently learning and frameworks you use

---

## Phase 2: Create Projects in Claude (30-45 min)

### Step 2.1: Create Your First Project

1. Open [claude.ai](https://claude.ai)
2. Click **Projects** in the left sidebar
3. Click **New Project**
4. Name it: `Business Ops`

### Step 2.2: Add Project Instructions

1. In your new project, click the **Project Instructions** area (gear icon or edit button)
2. Open `projects/business-ops/PROJECT_INSTRUCTIONS.md` from this repo
3. Copy the entire contents (everything below the "copy" line)
4. Paste into the Project Instructions field
5. **Important**: Replace placeholders like `[FOUNDER NAME]` and `[BUSINESS NAME]` with your actual info
6. Save

### Step 2.3: Upload Context Files

1. In the project, click **Add to Project** then **Upload files**
2. Upload your customized context files:
   - `business-snapshot.md`
   - `offers-and-pricing.md`
   - `active-clients.md`
3. Claude will now reference these in every conversation within this project

### Step 2.4: Repeat for Other Projects

Create these projects using the same process:

| Project | Folder | Priority | Purpose |
|---------|--------|----------|---------|
| Business Ops | `projects/business-ops/` | Start here | Day-to-day operations |
| Command Center | `projects/command-center/` | High | Strategic thinking, big decisions |
| Learning Alpha | `projects/learning-alpha/` | Medium | Research, skill development |
| Client Work | `projects/client-work/` | As needed | Per-client engagement tracking |

For **Client Work**, you can create one general project or create separate projects per major client using the `engagement-template.md` as a starting point.

### Step 2.5: Test Your Setup

Open your Business Ops project and try these prompts:
- "What are my current active priorities?"
- "Draft a proposal for a prospect who needs [your service]"
- "What's my capacity for new work right now?"

Claude should reference your uploaded context files to answer accurately. If it doesn't, verify the files are uploaded and visible in the project sidebar.

---

## Phase 3: Add Skills to Projects (15-20 min)

Skills are reusable prompts you paste into conversations when needed. They live in the `skills/` folder organized by category.

### How to Use Skills

1. Open a project conversation in Claude
2. When you need a specific skill, open the relevant file from `skills/`
3. Copy the prompt section (the part inside the code block)
4. Paste into the conversation
5. Fill in the bracketed placeholders
6. Send

### Recommended Starting Skills

Start with these three core skills:

| Skill | File | What It Does |
|-------|------|--------------|
| Context Loader | `skills/core/context-loader.md` | Formats raw info for context files |
| Decision Filter | `skills/core/decision-filter.md` | GO/NO-GO evaluation for opportunities |
| Output Templater | `skills/core/output-templater.md` | Formats output as emails, proposals, agendas |

### Adding More Skills

Browse the skill categories based on what you need:

- **`skills/sales-ops/`** -- Proposals, discovery prep, follow-up sequences
- **`skills/content/`** -- Social threads, newsletters, content repurposing
- **`skills/research/`** -- Market scanning, competitor analysis, synthesis

See `examples/example-skill-implementation.md` for a walkthrough of using a skill in practice.

---

## Phase 4: Establish Your Workflow (Ongoing)

### Daily Pattern

1. Open the relevant project based on what you're working on
2. Context is already loaded -- just start working
3. Use skills when you hit decision points or intake moments

### Weekly Maintenance

1. **Monday**: Review priorities in Command Center, plan the week
2. **Friday**: Update context files with anything significant that changed
3. **Monthly**: Review and clean up context files, remove stale info

### Adding New Context

When something significant happens (closed a deal, made a decision, learned something):
1. Use the `context-loader` skill in any project
2. Paste the formatted output into the relevant context file locally
3. Re-upload the updated file to your Claude project

### Updating Project Instructions

As your business evolves, your project instructions may need updating:
1. Edit the `PROJECT_INSTRUCTIONS.md` file locally
2. Copy the updated content
3. Paste into the Claude project instructions (replaces the old version)

---

## Phase 5: Expand (When Ready)

Once you've used the base system for at least a week, pick an expansion route:

| If you need... | Go to |
|----------------|-------|
| Better sales process | [Route A: Sales Ops](expansion-guides/route-a-sales-ops.md) |
| Content engine | [Route B: Content](expansion-guides/route-b-content.md) |
| Technical project support | [Route C: Technical](expansion-guides/route-c-technical.md) |
| Market intelligence | [Route D: Research](expansion-guides/route-d-research.md) |

Each guide explains what additional projects, skills, and context files to add.

---

## Troubleshooting

### "Claude doesn't seem to know my business context"

- Verify context files are uploaded to the project (check the project sidebar)
- Make sure you're in the right project, not a standalone chat
- Re-upload files if you've updated them locally -- Claude doesn't auto-sync

### "Project instructions seem too long"

- Keep instructions under 2000 tokens (~1500 words)
- Move detailed context to uploaded files instead of cramming it into instructions
- Use bullet points, not paragraphs

### "Not sure which project to use"

- **Strategy/planning/big decisions** -> Command Center
- **Operations/execution/client work** -> Business Ops
- **Learning/research/exploration** -> Learning Alpha
- **Client-specific deliverables** -> Client Work (or per-client project)

### "Skills feel clunky to use"

- Save frequently-used skills as text snippets in your OS or text expander
- Bookmark skill files for quick access
- After using a skill a few times, you'll internalize the framework and can shorthand it

---

## Creating Your Own Extensions

### New Project

Use the checklist in `templates/new-project-checklist.md` to add a project:
1. Create folder in `projects/`
2. Write `PROJECT_INSTRUCTIONS.md` using the template
3. Create context files
4. Set up the Claude project

### New Skill

Use `templates/new-skill-template.md`:
1. Identify a task you do repeatedly
2. Write the skill following the template structure
3. Test it 2-3 times and refine
4. Save to the appropriate `skills/` subdirectory

### New Context File

Use `templates/context-file-template.md`:
1. Identify information Claude should always have access to
2. Structure it with clear headers and placeholder text
3. Fill it in and upload to the relevant project

---

*Questions or improvements? Open an issue on the repo.*
