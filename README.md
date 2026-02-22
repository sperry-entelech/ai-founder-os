# AI Founder OS

A ready-to-clone infrastructure for solo founders, consultants, and operators who use Claude Pro as their primary AI operating system.

## What This Is

This repository contains a complete project structure, context templates, and reusable skills designed to turn Claude into a reliable business co-pilot. Instead of starting every conversation from scratch, you build persistent context that Claude references across sessions.

**The system gives you:**
- Pre-built project configurations for common founder workflows
- Context templates that capture your business state in Claude-friendly formats
- Copy-paste skills that turn Claude into a specialist on demand
- Expansion guides for growing the system as your business evolves

## Who This Is For

- Solo founders running a service business or SaaS
- Consultants managing multiple client engagements
- Operators who already use Claude Pro and want more leverage from it
- Anyone tired of re-explaining their business to AI every conversation

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/sperry-entelech/ai-founder-os.git
cd ai-founder-os
```

### 2. Customize your context files

Start with `projects/business-ops/context/`:
- Copy `business-snapshot-template.md` and fill in your business details
- Copy `offers-and-pricing-template.md` with your actual offers
- Copy `active-clients-template.md` with current engagements

### 3. Create your first Claude Project

1. Open Claude Pro and create a new Project called "Business Ops"
2. Paste the contents of `projects/business-ops/PROJECT_INSTRUCTIONS.md` into the Project Instructions
3. Upload your completed context files to the project
4. Start a conversation -- Claude now knows your business

### 4. Add skills as needed

Browse the `skills/` folder and paste relevant skill prompts into your conversations when you need specialized output.

See [SETUP.md](SETUP.md) for the full walkthrough.

## Repository Structure

```
ai-founder-os/
├── README.md
├── SETUP.md
├── projects/
│   ├── command-center/          # Strategic thinking & planning
│   │   ├── PROJECT_INSTRUCTIONS.md
│   │   └── context/
│   ├── business-ops/            # Day-to-day operations
│   │   ├── PROJECT_INSTRUCTIONS.md
│   │   └── context/
│   │       ├── business-snapshot-template.md
│   │       ├── offers-and-pricing-template.md
│   │       └── active-clients-template.md
│   ├── learning-alpha/          # Research & skill development
│   │   ├── PROJECT_INSTRUCTIONS.md
│   │   └── context/
│   │       ├── resources-template.md
│   │       └── frameworks-template.md
│   └── client-work/             # Client project management
│       ├── PROJECT_INSTRUCTIONS.md
│       └── context/
│           └── engagement-template.md
├── skills/
│   ├── core/                    # Foundation skills
│   │   ├── context-loader.md      # Structured info intake
│   │   ├── decision-filter.md     # GO/NO-GO evaluations
│   │   └── output-templater.md    # Format common deliverables
│   ├── sales-ops/               # Revenue operations
│   │   ├── proposal-generator.md  # Draft proposals from context
│   │   ├── discovery-prep.md      # Prepare for sales calls
│   │   └── follow-up-sequencer.md # Multi-touch follow-up plans
│   ├── content/                 # Content creation
│   │   ├── thread-writer.md       # Social media threads
│   │   ├── repurposer.md          # Transform content across formats
│   │   └── newsletter-drafter.md  # Email newsletter drafts
│   └── research/                # Research & analysis
│       ├── market-scanner.md      # Scan markets for opportunities
│       ├── competitor-analyst.md  # Competitive intelligence
│       └── synthesis-engine.md    # Synthesize complex topics
├── templates/                   # Meta-templates for extending the system
│   ├── new-project-checklist.md
│   ├── new-skill-template.md
│   └── context-file-template.md
├── expansion-guides/            # Grow your setup
│   ├── route-a-sales-ops.md
│   ├── route-b-content.md
│   ├── route-c-technical.md
│   └── route-d-research.md
└── examples/                    # Filled-out references
    ├── example-business-snapshot.md
    └── example-skill-implementation.md
```

## How It Works

Claude Projects let you attach persistent instructions and files to a conversation space. This repo gives you:

1. **Project Instructions** -- System prompts that define Claude's role and behavior for each workspace
2. **Context Files** -- Structured business data that Claude references instead of asking you to repeat yourself
3. **Skills** -- Specialized prompts you paste in when you need a specific type of output

The key insight: Claude is dramatically more useful when it has structured context about your business. A 30-minute setup saves hundreds of hours of re-explaining.

## Expansion Routes

Once the base system is running, expand into the area that matters most:

| Route | Focus | Start Here |
|-------|-------|------------|
| [Route A](expansion-guides/route-a-sales-ops.md) | Sales & Revenue Ops | Proposal automation, pipeline tracking |
| [Route B](expansion-guides/route-b-content.md) | Content & Authority | Threads, newsletters, repurposing |
| [Route C](expansion-guides/route-c-technical.md) | Technical Projects | Code review, architecture, debugging |
| [Route D](expansion-guides/route-d-research.md) | Research & Strategy | Market scanning, competitive intel |

## Contributing

This is an open template. Fork it, customize it, and if you build something that would help other founders, open a PR.

## License

MIT
