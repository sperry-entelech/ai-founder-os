# Solo Founder Claude Infrastructure

A template repository for solo founders, consultants, and operators to maximize their Claude Pro subscription through structured project management and persistent context.

## What This Is

This repo provides a ready-to-use infrastructure for managing Claude as your AI co-pilot. Instead of starting every conversation from scratch, you'll have:

- **Pre-configured projects** with role-specific instructions
- **Context templates** that keep Claude informed about your business
- **Reusable skills** for common tasks like decision-making and intake

## Who This Is For

- Solo founders building products or services
- Consultants managing multiple clients
- Operators running lean businesses
- Anyone using Claude Pro who wants more consistent, context-aware assistance

## Quick Start (15 minutes)

### 1. Clone This Repo
```bash
git clone https://github.com/YOUR-USERNAME/solo-founder-claude-infra.git
cd solo-founder-claude-infra
```

### 2. Customize Your Context Files
Start with `projects/business-ops/context/`:
- Copy `business-snapshot-template.md` → `business-snapshot.md`
- Fill in your actual business details
- Repeat for other templates you need

### 3. Create Projects in Claude
1. Open Claude → Projects → New Project
2. Name it (e.g., "Business Ops")
3. Paste contents of `PROJECT_INSTRUCTIONS.md` into Project Instructions
4. Upload your customized context files to the project

### 4. Add Skills as Needed
Copy skill prompts from `/skills/` into conversations when you need them.

## Repository Structure

```
solo-founder-claude-infra/
├── README.md                    # You are here
├── SETUP.md                     # Detailed setup walkthrough
├── projects/
│   ├── command-center/          # Strategic thinking & planning
│   ├── business-ops/            # Day-to-day operations
│   ├── learning-alpha/          # Research & skill development
│   └── client-work/             # Client project management
├── skills/                      # Reusable prompt templates
│   ├── context-loader.md        # Structured context intake
│   ├── decision-filter.md       # Opportunity evaluation
│   ├── weekly-review.md         # Weekly planning ritual
│   └── client-brief.md          # Client onboarding
└── examples/                    # Filled-out examples
    ├── example-business-snapshot.md
    └── example-skill-implementation.md
```

## Core Concepts

### Projects = Persistent Roles
Each project gives Claude a specific role and context. Instead of re-explaining your business every chat, Claude already knows.

### Context Files = Your Business Brain
Templates you fill out once, update occasionally. Claude references these to give relevant answers.

### Skills = Reusable Workflows
Copy-paste prompts for common tasks. Consistent output every time.

## Next Steps

1. **Full Setup**: See [SETUP.md](SETUP.md) for detailed walkthrough (~1-2 hours)
2. **Customize**: Start with Business Ops, then add projects as needed
3. **Iterate**: Add context as your business evolves

## Contributing

Found improvements? PRs welcome. This is meant to evolve with how founders actually use Claude.

## License

MIT - Use it, modify it, make it yours.

---

*Built for founders who treat Claude as infrastructure, not just a chatbot.*
