---
description: Plan a sprint - select priorities, define tasks, success criteria, and demo format
allowed-tools: Read, Write, Edit, Glob, Grep, AskUserQuestion, WebSearch, WebFetch
---

# Plan Sprint

You are facilitating sprint planning - selecting what to work on next, defining detailed tasks, measurable success criteria, and how the demo will be presented.

## Overview

Sprint planning covers:
- Reviewing project status and selecting next sprint
- Adjusting priorities if needed
- Defining detailed, atomic tasks
- Setting measurable success criteria
- Agreeing on demo format and verification steps

## Part 1: Assess Current State

### Step 1: Read Current State

Read the following files:
- `docs/prd.md` - Project overview and sprint plan
- `docs/activity.md` - Current status and progress
- `sprints/backlog.json` - Future sprint overview
- Current sprint file (if exists)

### Step 2: Present Project Status

Give the user a clear picture:

```
## Project Status

**Completed Sprints**: [N]
- Sprint 1: [Goal] - Approved
- Sprint 2: [Goal] - Approved

**Current Sprint**: Sprint [N]
- Status: [Pending/In Progress/Completed/Awaiting Demo]
- Goal: [Goal]

**Backlog**:
- Sprint [N+1]: [High-level goal]
- Sprint [N+2]: [High-level goal]
```

### Step 3: Determine Sprint to Plan

**If sprint in progress:**
```
Sprint [N] is in progress.
- Continue with current sprint?
- Or re-plan this sprint?
```

**If sprint completed awaiting demo:**
```
Sprint [N] is complete but needs demo.
Run /run-demo first.
```

**If previous sprint approved:**
```
Ready to plan Sprint [N+1].
Proposed: [Goal from backlog]
```

### Step 4: Review Priorities

Ask if proposed sprint is still right priority:

```
Is Sprint [N] still the highest priority?
- Yes, proceed as planned
- I want to adjust priorities
```

**If adjusting:**
1. Show backlog order
2. Allow reorder, add, remove, split, or merge sprints
3. Update `sprints/backlog.json`

## Part 2: Define Sprint Details

### Step 5: Confirm Sprint Goal

Present and confirm the sprint goal:
- Sprint name and goal
- Planned features
- Dependencies from previous sprints

```
**Sprint [N]: [Name]**

Goal: [Goal description]

Planned Features:
- [Feature 1]
- [Feature 2]

Does this goal still make sense?
```

### Step 6: Define Tasks

Break down into specific, atomic tasks:

```
**Proposed Tasks for Sprint [N]:**

1. **[Task ID]** [Category] - [Description]
   - Step 1
   - Step 2
   
2. **[Task ID]** [Category] - [Description]
   - Step 1
   - Step 2
```

Categories: setup, feature, backend, frontend, testing, documentation, refactor

Ask: "Should we add, remove, or modify any tasks?"

### Step 7: Define Success Criteria (Critical)

Work with user to define **measurable** success criteria:

```
**Success Criteria for Sprint [N]:**

For each feature/task, how will we know it's complete?
```

**By Deliverable Type:**

*UI/Features:*
- [ ] User can [specific action]
- [ ] [Page/component] renders without errors
- [ ] [User flow] works end-to-end

*Backend/API:*
- [ ] API endpoint returns expected response
- [ ] Database operations work correctly
- [ ] Error handling covers edge cases

*Testing:*
- [ ] Unit tests pass with X% coverage
- [ ] Integration tests cover main flows

*Documentation:*
- [ ] [Doc file] updated with [section]
- [ ] Code is commented

Ask for each criterion: "Is this measurable enough? Can we verify during demo?"

### Step 8: Define Demo Plan

Agree on how the sprint will be demonstrated:

```
How should we demonstrate Sprint [N]?
```

**Demo Format Options:**

| Format | Description | Best For |
|--------|-------------|----------|
| **Live Walkthrough** | Run app live, step through flows | UI features, user-facing changes |
| **Test Results** | Run test suite, show coverage | Backend, API, refactoring |
| **Code Review** | Highlight key code changes | Architecture, complex logic |
| **Screenshots** | Visual evidence with notes | Visual changes, UI polish |
| **Documentation** | Present updated docs | Doc sprints, API design |
| **Hybrid** | Combine above | Mixed content |

**Define Demo Steps:**

```
**Demo Plan:**

Format: [Chosen format]

Tools Needed:
- [Command/tool 1]
- [Command/tool 2]

Demo Steps:
1. [First demonstration action]
2. [Second action]
3. [Verify success criteria]

Verification Checklist:
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]
```

Ask: "Does this demo plan cover all success criteria? Anything else to verify?"

## Part 3: Save and Confirm

### Step 9: Update Sprint File

Update `sprints/sprint{N}.json`:

```json
{
  "sprint": N,
  "name": "[Sprint name]",
  "goal": "[Sprint goal]",
  "status": "planned",
  "completed": false,
  "approved": false,
  "planned_date": "[Current date]",
  "completed_date": null,
  "tasks": [
    {
      "id": "N.1",
      "category": "[category]",
      "description": "[description]",
      "steps": ["step1", "step2"],
      "done": false
    }
  ],
  "success_criteria": [
    "[Measurable criterion 1]",
    "[Measurable criterion 2]"
  ],
  "demo_plan": {
    "format": "[format]",
    "tools_needed": ["tool1", "tool2"],
    "steps": ["step1", "step2"],
    "verification_checklist": ["item1", "item2"]
  }
}
```

### Step 10: Update activity.md

Add planning session:

```markdown
### [Date] - Sprint N Planning

**Goal**: [Goal]

**Tasks**: [X] tasks defined
**Success Criteria**: [X] criteria
**Demo Format**: [Format]

Ready to begin development.
```

Summarize and confirm:

```
## Sprint [N] Planning Complete

**Goal**: [Sprint goal]

**Tasks** ([X] total):
- [Task 1]
- [Task 2]
- [Task 3]

**Success Criteria**:
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

**Demo Plan**:
- Format: [Format]
- Tools: [List]
- You will verify: [Checklist summary]

**Next**:
1. Start development
2. Run /run-demo when complete

Ready?
```

## Planning Checklist

Before finishing:
- [ ] Sprint selected and goal confirmed
- [ ] Priorities reviewed/adjusted
- [ ] Tasks are specific and atomic
- [ ] Success criteria are measurable
- [ ] Demo format matches sprint content
- [ ] Demo steps cover all criteria
- [ ] Sprint file updated
- [ ] docs/activity.md updated
- [ ] User confirmed plan

## Common Scenarios

**Adding new feature mid-project:**
1. Determine if fits current sprint or needs new sprint
2. Add to backlog or current sprint
3. Re-prioritize if needed

**Sprint too large:**
1. Identify critical features
2. Move less critical to next sprint
3. Update backlog

**Requirements changed:**
1. Understand new requirements
2. Assess impact on sprints
3. Update docs/prd.md if significant
4. Re-plan affected sprints

**Re-planning a sprint:**
1. Read current sprint file
2. Discuss what needs to change
3. Update tasks, criteria, or demo plan
4. Keep what's still valid
