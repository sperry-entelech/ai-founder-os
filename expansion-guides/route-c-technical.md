# Route C: Technical Projects

> Expand your setup to manage technical work -- code review, architecture decisions, debugging, and development projects.

## Who This Route Is For

- You're a technical founder building a product alongside running a business
- You do client work that involves code, systems, or technical implementation
- You want Claude to help with architecture decisions, code review, or debugging
- You're managing developers and need to stay sharp technically

## What You'll Add

### New Project: Dev Workspace

Create a dedicated Claude project for technical work:

**Folder**: `projects/dev-workspace/`

**PROJECT_INSTRUCTIONS.md**:
```markdown
## Role
You are the technical co-pilot for [FOUNDER NAME]. You assist with
architecture decisions, code review, debugging, and development planning
for [PROJECT/PRODUCT NAME].

## Context Awareness
Reference these uploaded context files:
- tech-stack.md - Current technology stack and infrastructure
- architecture-decisions.md - Record of key architectural choices
- active-projects.md - Current development priorities and status

## Primary Functions

### Architecture & Design
- Evaluate technical approaches and trade-offs
- Review system design decisions
- Identify potential scalability or security concerns
- Document architectural decisions

### Code Review & Quality
- Review code for bugs, security issues, and best practices
- Suggest refactoring opportunities
- Ensure consistency with project standards
- Check for edge cases and error handling

### Debugging & Problem Solving
- Help diagnose bugs from symptoms and error logs
- Suggest debugging strategies
- Trace through complex system interactions
- Identify root causes vs. symptoms

### Development Planning
- Break features into implementable tasks
- Estimate complexity and dependencies
- Identify technical risks in project plans
- Prioritize technical debt

## Constraints
- Reference tech stack context before suggesting technologies
- Flag when suggestions require new dependencies
- Prioritize simple, maintainable solutions over clever ones
- Ask clarifying questions before making assumptions about the codebase
- Always consider security implications

## Output Style
- Code examples should be complete and runnable
- Explain the "why" behind technical recommendations
- Use diagrams (ASCII) for architecture discussions
- Flag assumptions explicitly
```

### New Context Files

**1. Tech Stack (`tech-stack.md`)**
```markdown
## Technology Stack

### Frontend
- Framework: [e.g., Next.js 14]
- Language: [e.g., TypeScript]
- Styling: [e.g., Tailwind CSS]
- State management: [e.g., Zustand]
- Key libraries: [list important ones]

### Backend
- Runtime: [e.g., Node.js 20]
- Framework: [e.g., Express / Fastify]
- Database: [e.g., PostgreSQL via Supabase]
- Auth: [e.g., Clerk]
- Key services: [list]

### Infrastructure
- Hosting: [e.g., Vercel]
- CI/CD: [e.g., GitHub Actions]
- Monitoring: [e.g., Sentry]
- DNS: [e.g., Cloudflare]

### Development
- Package manager: [e.g., pnpm]
- Monorepo tool: [e.g., Turborepo]
- Testing: [e.g., Vitest + Playwright]
- Linting: [e.g., ESLint + Prettier]

## Conventions
- [e.g., "All API routes return { data, error } shape"]
- [e.g., "Database migrations through Drizzle ORM"]
- [e.g., "Feature flags via PostHog"]

## Known Technical Debt
- [Debt item]: [Impact] | [Priority]
```

**2. Architecture Decisions (`architecture-decisions.md`)**
```markdown
## Architecture Decision Records (ADRs)

### ADR-001: [Decision Title]
- **Date**: [When decided]
- **Status**: [Accepted / Superseded / Deprecated]
- **Context**: [Why this decision was needed]
- **Decision**: [What we decided]
- **Alternatives considered**: [What else we evaluated]
- **Consequences**: [Trade-offs and implications]

### ADR-002: [Decision Title]
[Same structure]
```

**3. Active Dev Projects (`active-dev-projects.md`)**
```markdown
## Current Development

### [Feature/Project Name]
- **Priority**: [P0 / P1 / P2]
- **Status**: [Planning / In Progress / Review / Done]
- **Description**: [What we're building and why]
- **Technical approach**: [How we're building it]
- **Open questions**: [Unresolved technical decisions]
- **Dependencies**: [What this blocks or is blocked by]
```

### New Skills to Create

**Bug Report Analyzer** (`skills/technical/bug-analyzer.md`):
```markdown
## Prompt
I have a bug to investigate. Help me diagnose it.

**Symptoms**: [What's happening]
**Expected behavior**: [What should happen]
**Error messages**: [Paste any errors]
**Steps to reproduce**: [How to trigger it]
**What I've tried**: [Debugging steps so far]
**Relevant code**: [Paste relevant sections]

Please help me:
1. Identify likely root causes (ranked by probability)
2. Suggest debugging steps to confirm
3. Propose a fix for the most likely cause
4. Identify what tests should be added to prevent regression
```

**Feature Breakdown** (`skills/technical/feature-breakdown.md`):
```markdown
## Prompt
Break this feature into implementable tasks.

**Feature**: [What we're building]
**User story**: [As a [user], I want to [action], so that [benefit]]
**Constraints**: [Technical limitations, timeline, etc.]

Please provide:
1. Task breakdown (ordered by dependency)
2. Estimated complexity for each (S/M/L)
3. Technical risks and unknowns
4. Suggested implementation order
5. What can be parallelized
```

## Setup Steps

1. **Document your tech stack** -- Write the tech-stack.md file (30 min)
2. **Record key decisions** -- Write 3-5 past architecture decisions as ADRs (45 min)
3. **Create the Dev Workspace project** in Claude (15 min)
4. **Upload context files** and test with a real technical question

## Example Use Cases

### Architecture Review
"I'm thinking about adding real-time notifications. Should I use WebSockets, SSE, or a service like Pusher? Walk me through the trade-offs given our stack."

### Code Review
Paste code into the conversation and ask: "Review this for bugs, security issues, and maintainability. Reference our conventions."

### Sprint Planning
"Here are the features we want to ship this sprint: [list]. Break each into tasks, estimate complexity, and flag any dependencies or risks."

---

*This route is highest impact for technical founders who build and ship alongside running their business.*
