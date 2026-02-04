# Project Management - [Project Name]

## Overview

[Brief description of the project and what the PM system tracks]

**Framework**: SCRUM Solo (adapted for individual work)
**Developer**: [Name]
**Sprint Duration**: [X] week(s)
**Current Focus**: [Current phase or epic]

## Structure

```
Project-Management/
├── README.md                     # This file
├── project-charter.md            # Vision, stakeholders, constraints, DoD
├── Backlog/
│   └── Product-Backlog.md        # Prioritized backlog + Epic Roadmap
├── Epics/
│   ├── E1_[Epic-Name].md         # Epic definitions
│   └── ...
├── Stories/
│   ├── E1-S1_[Story-Name].md     # User stories by epic
│   └── ...
├── Sprints/
│   ├── Sprint-01/
│   │   ├── sprint-backlog.md     # Sprint commitment & daily progress
│   │   └── sprint-retrospective.md
│   └── ...
└── _Archive/                     # Completed or deprecated items
```

## Quick Links

- **Current Sprint**: [Sprints/Sprint-NN/sprint-backlog.md](Sprints/Sprint-NN/sprint-backlog.md)
- **Product Backlog**: [Backlog/Product-Backlog.md](Backlog/Product-Backlog.md)
- **Project Charter**: [project-charter.md](project-charter.md)

## Current Status

**Active Epic(s)**: [E1: Epic Name]
**Sprint**: [N]
**Sprint Goal**: [Goal]

### Progress Summary

| Epic | Status | Progress |
|------|--------|----------|
| E1 | [Status] | [X]% |
| E2 | [Status] | [X]% |

## Getting Started

1. **Understand the vision**: Read `project-charter.md`
2. **See the roadmap**: Check `Backlog/Product-Backlog.md`
3. **Current work**: See `Sprints/Sprint-NN/sprint-backlog.md`
4. **Deep dive**: Explore `Epics/` and `Stories/`

## Sprint Cadence

| Day | Activity |
|-----|----------|
| [Day 1] | Sprint Planning |
| Daily | Check-in (optional) |
| [Last Day] | Sprint Review + Retrospective |

## Story Pointing Reference

| Points | Complexity | Time |
|--------|------------|------|
| 1 | Trivial | ~1-2h |
| 2 | Simple | ~half day |
| 3 | Moderate | ~1 day |
| 5 | Significant | ~2-3 days |
| 8 | Complex | ~1 week |

## For AI Agents

### Key Context
- This is SCRUM adapted for solo work
- Stories link to parent epics via ID (E1-S1 = Epic 1, Story 1)
- Story points = complexity + uncertainty, not strict time
- Definition of Done in `project-charter.md`

### When Creating New Artifacts
1. **Epic**: Create in `Epics/EN_Epic-Name.md`, add to Product Backlog
2. **Story**: Create in `Stories/EN-SN_Story-Name.md`, link to epic
3. **Sprint**: Create folder `Sprints/Sprint-NN/` with backlog and retro templates

### Naming Conventions
- Epics: `EN_Name.md` (E1, E2, E3...)
- Stories: `EN-SN_Name.md` (E1-S1, E1-S2...)
- Sprints: `Sprint-NN/` (Sprint-01, Sprint-02...)

---

**Last Updated**: [Date]
**Maintained by**: [Name]
