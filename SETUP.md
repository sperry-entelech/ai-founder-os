# Solo Founder Claude Infrastructure - Setup Guide

Complete setup walkthrough. Estimated time: 1-2 hours.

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

1. Copy `business-snapshot-template.md` → `business-snapshot.md`
2. Fill in each section:
   - **Business Identity**: Name, what you do, who you serve
   - **Current Phase**: Where you are in the business journey
   - **Key Metrics**: Numbers that matter (revenue, clients, etc.)
   - **Active Priorities**: Top 3 things you're focused on

**Tip**: Don't overthink it. You can always update later.

### Step 1.2: Offers & Pricing

1. Copy `offers-and-pricing-template.md` → `offers-and-pricing.md`
2. Document your current offerings:
   - Service/product names
   - Price points
   - What's included
   - Ideal customer for each

### Step 1.3: Active Clients (if applicable)

1. Copy `active-clients-template.md` → `active-clients.md`
2. Add current clients:
   - Client name
   - Engagement type
   - Key contacts
   - Status and next steps

---

## Phase 2: Create Projects in Claude (30-45 min)

### Step 2.1: Create Your First Project

1. Open [claude.ai](https://claude.ai)
2. Click **Projects** in the left sidebar
3. Click **New Project**
4. Name it: `Business Ops`

### Step 2.2: Add Project Instructions

1. In your new project, click **Project Instructions** (gear icon)
2. Open `projects/business-ops/PROJECT_INSTRUCTIONS.md` from this repo
3. Copy the entire contents
4. Paste into the Project Instructions field
5. **Important**: Replace placeholders like `[FOUNDER NAME]` with your info
6. Save

### Step 2.3: Upload Context Files

1. In the project, click **Add to Project** → **Upload files**
2. Upload your customized context files:
   - `business-snapshot.md`
   - `offers-and-pricing.md`
   - `active-clients.md`
3. Claude will now reference these in every conversation within this project

### Step 2.4: Repeat for Other Projects

Create these projects using the same process:

| Project | Purpose | Priority |
|---------|---------|----------|
| Command Center | Strategic thinking, big decisions | High |
| Business Ops | Day-to-day operations | High |
| Learning Alpha | Research, skill development | Medium |
| Client Work | Managing client projects | As needed |

---

## Phase 3: Add Skills to Projects (15-20 min)

Skills are reusable prompts you paste into conversations when needed.

### How to Use Skills

1. Open a project conversation
2. When you need a skill, open the relevant file from `/skills/`
3. Copy the skill prompt
4. Paste into the conversation
5. Follow the instructions in the skill

### Recommended Starting Skills

| Skill | What It Does | When to Use |
|-------|--------------|-------------|
| `context-loader.md` | Formats new info for context files | After calls, meetings, decisions |
| `decision-filter.md` | Evaluates opportunities | When considering new projects/clients |
| `weekly-review.md` | Structures weekly planning | Every Monday morning |

---

## Phase 4: Establish Your Workflow (Ongoing)

### Daily Pattern

1. Open relevant project based on what you're working on
2. Context is already loaded - just start working
3. Use skills when you hit decision points or intake moments

### Weekly Maintenance

1. **Monday**: Run weekly review skill in Command Center
2. **Friday**: Update context files with anything significant that changed
3. **Monthly**: Review and clean up context files, remove stale info

### Adding New Context

When something significant happens:
1. Use the `context-loader.md` skill
2. Paste the formatted output into the relevant context file
3. Re-upload the file to your Claude project

---

## Troubleshooting

### "Claude doesn't seem to know my business context"

- Verify context files are uploaded to the project (check Project sidebar)
- Make sure you're in the right project (not a standalone chat)
- Re-upload files if you've updated them locally

### "Project instructions seem too long"

- Keep instructions under 2000 tokens
- Move detailed context to uploaded files instead
- Use bullet points, not paragraphs

### "Not sure which project to use"

- **Strategy/planning** → Command Center
- **Operations/execution** → Business Ops
- **Learning/research** → Learning Alpha
- **Client-specific** → Client Work (or create project per major client)

---

## Customization Ideas

### Add Project Per Major Client

For clients with significant ongoing work:
1. Create new folder: `projects/client-[name]/`
2. Copy structure from `client-work/`
3. Customize PROJECT_INSTRUCTIONS.md for that client
4. Add client-specific context files

### Create Custom Skills

For tasks you do repeatedly:
1. Notice the pattern
2. Write a skill following the template in `/skills/`
3. Test it a few times
4. Save to your `/skills/` folder

### Integrate with Your Stack

- Export key context to Notion/Obsidian for backup
- Set calendar reminders for weekly reviews
- Create snippets for frequently-used skills

---

## Next Steps

1. ✅ Complete Phase 1-3 above
2. Use the system for one full week
3. Note what's missing or friction points
4. Iterate on your context and skills

---

*Questions? Open an issue on the repo.*
