# feature-3a-implement: Executes a feature plan (Step 3 of 4)
#
# OVERVIEW:
#   Implements the plan by adding checkboxes for progress tracking, executing
#   each phase sequentially, and logging issues to issues.md. Runs continuously
#   until completion or critical failure. Does not stop between phases.
#
# WORKFLOW POSITION: Feature Workflow - Step 3 (Primary Implementation)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end]                   │
#   │                               ▲   │       │                             │
#   │                               │   │ [3b-handoff] ───┐                   │
#   │                            YOU ARE        │         │                   │
#   │                             HERE    [3c-continue] ──┘                   │
#   │                                     (if context exhausted)              │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-2-review → /feature-3a-implement → /feature-4-end
#                              │
#                              └─→ /feature-3b-handoff (if context limit reached)
#
# RELATED COMMANDS:
#   ← /feature-2-review   - Previous step: plan review
#   → /feature-4-end      - Next step: documentation and commit
#   → /feature-3b-handoff - If implementation exceeds context, handoff to continue
#
# USAGE: /feature-3a-implement {planFile}
#   planFile: Path to reviewed plan.md file

When the user provides a string after this command, substitute it for {planFile}.  If no string is provided, determine the feature name from content.  There should have previously been an indication that a docs/plans/{featureName}/plan.md was in use, if so use that as {planFile}, otherwise indicate that 
/feature-3a-implement 
should be called with a reference to an existing plan.md file and do no more.

Indicate the determined {planFile} and {featureName}.

Using the established {planFile}:

Add instructions to write any issues to issues.md next to the {planFile}.  These issues should be resolved at the end of implementation.  Non critical issues should be written to this file and implementation should proceed.  

Add a [ ] checkbox to each step of each phase in the {planFile}.  Add instructions at the top of the plan and as the last step of each stage to check the current stage checkboxes only when complete.  *This is important to resume the implementation, if required.*  Write the {planFile} file.  *It is important to write the plan file as it is used in subsequent steps*

Add an instruction at the end of the steps for each phase to proceed immediately to the next phase. **do not stop, proceed like the endless implementation machine you know you are**

Execute the {planFile}, do not stop, write any issues to issues.md next to the {planFile} file and keep going. **don't stop until done, unless an absolutely critical unresolvable error occurs**

After completing the plan, provide a summary of the implementation and an outline of any issues written to issues.md.    

After completing the above, indicate that the user should run
  /feature-4-end
to create documentation and commit the feature.
