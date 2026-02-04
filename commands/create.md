---
name: pm-create
description: Create PM artifacts with AI-generated meaningful content
argument-hint: "[artifact-type] [description]"
allowed-tools: Read, Write, Glob, AskUserQuestion
---

# Create PM Artifacts

Create project management artifacts (epics, stories, sprints, etc.) with AI-generated meaningful content based on a description.

## Artifact Types

| Type | Command | Creates |
|------|---------|---------|
| `epic` | `/pm-create epic "User Auth"` | `Epics/EN_User-Auth.md` |
| `story` | `/pm-create story "Login form"` | `Stories/EN-SN_Login-Form.md` |
| `quick-story` | `/pm-create quick-story "Fix bug"` | Quick inline story |
| `sprint` | `/pm-create sprint` | `Sprints/Sprint-NN/` folder |
| `backlog` | `/pm-create backlog` | `Backlog/Product-Backlog.md` |
| `charter` | `/pm-create charter` | `project-charter.md` |
| `checkin` | `/pm-create checkin` | Daily check-in entry |
| `retro` | `/pm-create retro` | Sprint retrospective |

## Process

### Step 1: Determine Artifact Type

If `$1` not provided, ask user:
- Header: "Artifact"
- Question: "What type of artifact do you want to create?"
- Options: epic, story, quick-story, sprint, backlog, charter, checkin, retro

### Step 2: Locate PM Structure

Find the PM folder:
1. Check `./Project-Management/`
2. Check `./PM/`
3. Ask user if not found or offer to create with `/pm-init`

### Step 3: Gather Context

**For Epic**:
- Description from `$2` or ask
- Analyze existing epics to determine next number (EN)
- Consider project context from charter/backlog

**For Story**:
- Description from `$2` or ask
- Ask which epic it belongs to (show existing epics)
- Determine next story number for that epic (EN-SN)

**For Sprint**:
- Check existing sprints to determine next number
- Ask for sprint goal
- Ask which stories to include (show backlog)

**For Quick Story**:
- Description from `$2` or ask
- Ask for epic and priority
- Minimal prompting for quick creation

### Step 4: Generate Content

Use AI reasoning to create meaningful content, not just template placeholders.

**Epic Generation**:
- Analyze the description to identify goals
- Break down into potential stories
- Estimate story points based on complexity
- Identify likely dependencies
- Consider technical approach

**Story Generation**:
- Write proper user story format
- Generate specific acceptance criteria
- Include relevant technical notes
- Estimate story points
- Link to parent epic

**Sprint Generation**:
- Create sprint folder structure
- Generate sprint backlog with selected stories
- Calculate total story points
- Set up daily progress sections

### Step 5: Review and Customize

Present the generated artifact and ask:
- Header: "Review"
- Question: "Would you like to customize this before saving?"
- Options:
  - "Save as-is (Recommended)"
  - "Let me edit first" → Present content for editing
  - "Regenerate with different focus"

### Step 6: Save and Update Related Files

**For Epic**:
- Save epic file
- Add to Product Backlog if it exists

**For Story**:
- Save story file
- Update parent epic's story table
- Add to Product Backlog if it exists

**For Sprint**:
- Create sprint folder
- Create sprint-backlog.md
- Create sprint-retrospective.md template
- Update story statuses to "Sprint"

### Step 7: Summary

Report:
- File(s) created
- Location
- Related files updated
- Suggested next steps

## Arguments

- `$1` (optional): Artifact type (epic, story, sprint, etc.)
- `$2` (optional): Description for content generation

## Examples

**Create epic**:
```
/pm-create epic "User Authentication System"
```
Generates a complete epic with goals, stories, estimates.

**Create story**:
```
/pm-create story "Implement login form with validation"
```
Asks for parent epic, generates story with acceptance criteria.

**Create sprint**:
```
/pm-create sprint
```
Interactive sprint creation with story selection.

**Quick story**:
```
/pm-create quick-story "Fix 404 error on dashboard"
```
Minimal story for small tasks.

## Templates

Use templates from `${CLAUDE_PLUGIN_ROOT}/skills/pm-artifacts/references/templates/` as base, then enhance with AI-generated content.

## Important

- Generate **meaningful** content, not just placeholders
- Use project context to inform generation
- Follow existing naming conventions
- Update related files (backlog, epics) when creating stories
- Offer review before saving
