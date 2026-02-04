---
name: pm-refactor
description: Analyze and upgrade existing PM structure with confirmation
argument-hint: "[pm-folder-path]"
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Refactor Existing PM Structure

Analyze an existing PM folder structure, identify gaps or improvements, and upgrade with user confirmation.

## Process

### Step 1: Locate PM Structure

1. If path provided as `$1`, use that
2. Otherwise, search for common PM folder names:
   - `./Project-Management/`
   - `./PM/`
   - `./.pm/`
   - `./project-management/`
3. If multiple found, ask user to select
4. If none found, suggest using `/pm-init` instead

### Step 2: Analyze Existing Structure

Scan the PM folder and identify:

**Present Artifacts**:
- [ ] README.md
- [ ] project-charter.md
- [ ] Product Backlog (Backlog/Product-Backlog.md)
- [ ] Epics folder with epic files
- [ ] Stories folder with story files
- [ ] Sprints folder with sprint folders
- [ ] Archive folder

**Content Analysis**:
- Epic naming convention (EN_Name.md pattern?)
- Story naming convention (EN-SN_Name.md pattern?)
- Sprint folder structure
- Template completeness (all required sections?)

### Step 3: Generate Improvement Report

Create a clear report of findings:

```markdown
## PM Structure Analysis: [Path]

### Current State
- ✅ [What exists and is good]
- ⚠️ [What exists but could be improved]
- ❌ [What is missing]

### Recommended Changes

1. **[Change Category]**
   - Current: [What it is now]
   - Proposed: [What it should be]
   - Impact: [What this affects]

2. **[Change Category]**
   - Current: [What it is now]
   - Proposed: [What it should be]
   - Impact: [What this affects]

### Files to Create
- [file1.md] - [Purpose]
- [file2.md] - [Purpose]

### Files to Update
- [file1.md] - [What changes]
- [file2.md] - [What changes]
```

### Step 4: Get User Confirmation

Use AskUserQuestion:

- Header: "Changes"
- Question: "Which changes would you like to apply?"
- multiSelect: true
- Options based on analysis:
  - "Add missing README.md"
  - "Add missing project-charter.md"
  - "Standardize epic naming (EN_Name.md)"
  - "Add missing template sections"
  - "Create Sprints folder structure"
  - "Add Definition of Done templates"
  - etc.

### Step 5: Apply Changes

For each approved change:

1. **Creating new files**: Use templates from `${CLAUDE_PLUGIN_ROOT}/skills/pm-artifacts/references/templates/`

2. **Updating existing files**:
   - Read current content
   - Preserve existing content where possible
   - Add missing sections
   - Fix formatting issues

3. **Renaming files**:
   - Only if user explicitly approved
   - Keep backup in _Archive if significant changes

### Step 6: Summary

Report what was changed:
- Files created
- Files modified
- Files renamed (if any)
- Backup locations (if any)
- Suggested next steps

## Arguments

- `$1` (optional): Path to PM folder to analyze

## Examples

**Basic usage**:
```
/pm-refactor
```
Auto-detect PM folder in current directory.

**With path**:
```
/pm-refactor ./Project-Management
```
Analyze specific folder.

## Important

- NEVER make changes without user confirmation
- Preserve existing content when updating files
- Create backups of modified files in _Archive
- Explain the "why" behind each recommendation
- Be clear about what will change vs. what will be preserved
