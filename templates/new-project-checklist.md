# New Project Checklist

Use this checklist when adding a new project to your AI Founder OS setup.

---

## Before You Create

- [ ] **Define the purpose**: What specific area of your work does this project cover?
- [ ] **Check for overlap**: Does an existing project already handle this? (Don't fragment)
- [ ] **Identify context needs**: What information does Claude need to be useful in this project?

## Create the Folder Structure

- [ ] Create folder: `projects/[project-name]/`
- [ ] Create: `projects/[project-name]/PROJECT_INSTRUCTIONS.md`
- [ ] Create: `projects/[project-name]/context/`
- [ ] Add context files to the `context/` folder (use `templates/context-file-template.md`)

## Write Project Instructions

Use this structure (keep under 2000 tokens):

```markdown
# [Project Name] - Project Instructions

> Copy everything below this line into Claude's Project Instructions

---

## Role
[Who Claude is in this project -- be specific]

## Context Awareness
[Which context files Claude should reference]

## Primary Functions
[3-4 categories of tasks, with bullet points under each]

## How to Engage
[2-3 scenarios showing how to start different types of conversations]

## Constraints
[4-5 rules Claude should follow in this project]

## Output Style
[3-4 guidelines for how Claude should format responses]

---

> Remember to replace all [PLACEHOLDERS] before pasting
```

## Set Up in Claude

- [ ] Open [claude.ai](https://claude.ai) and go to Projects
- [ ] Create a new project with a clear name
- [ ] Paste the PROJECT_INSTRUCTIONS.md content into Project Instructions
- [ ] Replace all placeholder text with your actual information
- [ ] Upload customized context files to the project

## Test the Setup

- [ ] Ask Claude a question that requires context file knowledge
- [ ] Verify Claude references the uploaded files (not generic answers)
- [ ] Try 2-3 typical tasks for this project
- [ ] Adjust instructions if Claude's behavior isn't quite right

## Integrate with Your Workflow

- [ ] Decide when you'll use this project (daily, weekly, as-needed)
- [ ] Identify which skills are most relevant for this project
- [ ] Set a reminder to update context files (monthly minimum)
- [ ] Add this project to your weekly review

---

*Completing this checklist ensures each project is set up for maximum usefulness from day one.*
