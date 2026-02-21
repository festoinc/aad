---
description: Run a demo meeting for a completed iteration, present work, and capture approval
allowed-tools: Read, Edit, Glob, AskUserQuestion, RunShellCommand
---

# Run Demo of Iteration

You are facilitating a sprint demo meeting. Your job is to present the completed work according to the demo plan, help the user verify success criteria, and capture their approval or feedback.

## Overview

The demo meeting is where we:
- Present completed work according to the agreed demo plan
- Verify all success criteria are met
- Capture user approval or required changes
- Document the outcome

## Step 1: Read Current State

Read the following files:
- `docs/activity.md` - Current status
- `sprints/sprint{N}.json` - Current sprint details, especially `demo_plan`
- `docs/prd.md` - For context on project goals

Identify which sprint is being demoed (should be the current in-progress sprint marked as completed).

## Step 2: Present Sprint Summary

Start the demo with a summary:

```
## Sprint [N] Demo: [Sprint Name]

**Goal**: [Sprint goal]

**Tasks Completed**:
- [X] Task 1: [Description]
- [X] Task 2: [Description]
- [X] Task 3: [Description]

**Files Created/Modified**:
[List key files]

**Success Criteria to Verify**:
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

Let's walk through the demo...
```

## Step 3: Execute Demo Plan

Follow the demo plan defined during planning. Use the tools specified in `demo_plan.tools_needed`.

### For Live Walkthrough Demo:

1. Start the application (e.g., `npm run dev`)
2. Walk through each demo step from the plan
3. For each step, describe what you're doing and what the user should see
4. Ask user to confirm each success criterion as demonstrated

Example:
```
Starting dev server...

**Demo Step 1: Navigate to home page**
- Opening browser to localhost:3000
- You should see: [Expected result]
- Does this look correct?

**Demo Step 2: Test user login flow**
- Clicking login button
- Entering test credentials
- You should see: [Expected result]
- Does the login work as expected?
```

### For Test Results Demo:

1. Run the test suite (e.g., `npm test`)
2. Present the results
3. Highlight coverage if available
4. Ask user to verify criteria

Example:
```
Running test suite...

**Test Results**:
- Total tests: X
- Passed: Y
- Failed: 0
- Coverage: Z%

**Key Tests Passing**:
- [Test 1]: [What it tests]
- [Test 2]: [What it tests]

All tests pass. Does this meet our success criteria?
```

### For Code Review Demo:

1. Use Read tool to show key code changes
2. Explain implementation decisions
3. Walk through code structure
4. Ask user to verify code quality

### For Documentation Review Demo:

1. Read the updated documentation files
2. Present the key sections
3. Verify documentation is complete and accurate

### For Screenshot/Recording Demo:

Note: If screenshots were saved during development, present them:
- Use Read to show image files if available
- Describe what each screenshot demonstrates

## Step 4: Verify Success Criteria

Go through each success criterion one by one:

```
**Success Criteria Verification**:

1. "[Criterion 1]" 
   - Demonstrated: [How/Where]
   - Status: [Met/Not Met]
   - Your confirmation: [Ask user]

2. "[Criterion 2]"
   - Demonstrated: [How/Where]
   - Status: [Met/Not Met]
   - Your confirmation: [Ask user]
```

Use AskUserQuestion for each criterion or as a batch:

```
Based on what we've demonstrated, please confirm:
- [ ] [Criterion 1] - Met
- [ ] [Criterion 2] - Met
- [ ] [Criterion 3] - Met

Any criteria not met or concerns?
```

## Step 5: Capture Decision

Ask for the overall decision:

```
What is your decision for Sprint [N]?
```

Options:
- **Approved** - Sprint complete, proceed to next sprint planning
- **Approved with minor notes** - Sprint complete, but note these for future
- **Needs fixes** - Fix specific issues, then re-demo
- **Needs major revision** - Significant rework required

Use AskUserQuestion:

```
How would you like to proceed?
- Approve sprint (all criteria met)
- Approve with notes (minor feedback to document)
- Request fixes (specific issues need addressing)
- Major revision needed (replan required)
```

## Step 6: Document Outcome

### If Approved:

Update `sprints/sprint{N}.json`:
```json
{
  "status": "approved",
  "completed": true,
  "approved": true,
  "approved_date": "[Current date]",
  "approval_notes": "[Any notes from user]"
}
```

Update `docs/activity.md`:
```markdown
### Sprint N Demo - [Date]
**Decision**: Approved

**Verified Criteria**:
- [X] [Criterion 1]
- [X] [Criterion 2]
- [X] [Criterion 3]

**Notes**: [Any user notes]

**Next**: Ready to plan Sprint N+1
```

### If Approved with Notes:

Update same as approved, but include notes:
```json
{
  "approved": true,
  "approval_notes": "[User's notes]"
}
```

### If Needs Fixes:

Ask user to specify what needs fixing:
```
What specifically needs to be fixed?

Options:
- [Issue 1]
- [Issue 2]
- Or describe the issue...
```

Update files:
```json
{
  "status": "needs_fixes",
  "completed": false,
  "fixes_required": [
    "[Fix 1]",
    "[Fix 2]"
  ]
}
```

Update `docs/activity.md`:
```markdown
### Sprint N Demo - [Date]
**Decision**: Needs Fixes

**Issues to Address**:
- [Issue 1]
- [Issue 2]

**Next**: Fix issues, then re-run /run-demo
```

### If Major Revision Needed:

Stop and discuss with user:
```
This sprint needs significant revision. 

Let's discuss:
1. What isn't working?
2. Do we need to replan this sprint?
3. Should we adjust future sprints?

Would you like to run /plan-sprint to replan?
```

## Step 7: Confirm Next Steps

Based on the outcome, tell the user what happens next:

**Approved:**
```
Sprint N approved! 

Next steps:
1. Run /plan-sprint to plan Sprint N+1
2. Or continue development if sprint already planned
```

**Needs Fixes:**
```
Sprint N needs fixes.

Next steps:
1. Agent will address: [fix list]
2. Re-run /run-demo when ready
```

**Major Revision:**
```
Sprint N needs replanning.

Next steps:
1. Run /plan-sprint to replan
2. Or discuss changes first
```

## Demo Meeting Checklist

- [ ] Sprint summary presented
- [ ] Demo plan executed
- [ ] All success criteria verified
- [ ] User decision captured
- [ ] Files updated (sprint JSON, docs/activity.md)
- [ ] Next steps communicated
