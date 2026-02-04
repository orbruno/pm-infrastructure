---
name: pm-init
description: Initialize PM infrastructure in a project with interactive setup
argument-hint: "[project-name] [location]"
allowed-tools: Read, Write, Bash, Glob, AskUserQuestion
---

# Initialize Project Management Infrastructure

Create a complete PM structure for a project using SCRUM Solo methodology adapted for individual developers.

## Process

### Step 1: Gather Information

Use AskUserQuestion to collect:

1. **Project Name**: If not provided as argument, ask for it
   - Header: "Project"
   - Question: "What is the name of this project?"
   - Options: Use $1 if provided, otherwise ask

2. **Location**: Where to create the PM structure
   - Header: "Location"
   - Question: "Where should the PM structure be created?"
   - Options:
     - "./Project-Management" (Recommended - in current project)
     - Custom path (let user specify)

3. **Methodology**: What approach to use
   - Header: "Methodology"
   - Question: "Which methodology should be used?"
   - Options:
     - "SCRUM Solo (Recommended)" - Full SCRUM adapted for solo work
     - "Kanban Hybrid" - Lighter, flow-based approach
     - "Minimal" - Just backlog and stories, no sprints

4. **Initial Setup**: What to include
   - Header: "Setup"
   - Question: "What should be included in the initial setup?"
   - multiSelect: true
   - Options:
     - "Project Charter" - Vision and constraints
     - "Product Backlog" - Prioritized work items
     - "First Epic template" - Example epic to start
     - "Sprint folder" - Ready for sprint planning

### Step 2: Create Structure

Based on selections, create the folder structure:

```
[Location]/
├── README.md                     # From pm-readme.md template
├── project-charter.md            # If selected
├── Backlog/
│   └── Product-Backlog.md        # If selected
├── Epics/
│   └── E1_[First-Epic].md        # If selected
├── Stories/
│   └── (empty, ready for stories)
├── Sprints/
│   └── Sprint-01/                # If selected
│       ├── sprint-backlog.md
│       └── sprint-retrospective.md
└── _Archive/
    └── (empty, for deprecated items)
```

Use templates from `${CLAUDE_PLUGIN_ROOT}/skills/pm-artifacts/references/templates/`

### Step 3: Customize Templates

Replace placeholders in templates:
- `[Project Name]` → Actual project name
- `[Date]` → Current date
- `[Name]` → "Orlando Bruno" or from user context
- `[Status]` → "Backlog" or appropriate initial status

### Step 4: GTD Awareness (Informational)

After creation, inform user:

> **GTD Integration Note**: Your PM system is now operational-level tracking.
> If you use GTD, add this project to `projects-registry.md` and reference
> the PM folder. GTD tracks "what's next" at meta-level, PM tracks details.

Do NOT require GTD configuration or modify GTD files.

### Step 5: Summary

Report what was created:
- List of files created
- Location of PM structure
- Suggested next steps:
  1. Review and customize project-charter.md
  2. Add initial epics to backlog
  3. Plan first sprint

## Arguments

- `$1` (optional): Project name
- `$2` (optional): Location path

## Examples

**Basic usage**:
```
/pm-init
```
Interactive prompts for all options.

**With project name**:
```
/pm-init "My New Project"
```
Uses provided name, prompts for other options.

**Full specification**:
```
/pm-init "My Project" ./PM
```
Uses provided name and location.

## Important

- Check if PM structure already exists at location before creating
- If exists, suggest using `/pm-refactor` instead
- Use relative paths from current working directory
- Create all parent directories as needed
