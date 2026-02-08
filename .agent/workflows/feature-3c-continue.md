# feature-3c-continue: Resumes implementation after handoff (Step 3c - Optional)
#
# OVERVIEW:
#   Continues plan execution from where 3b-handoff left off. Reads checkbox
#   status to skip completed phases/steps, then proceeds with remaining work.
#   Runs continuously until completion, logging issues to issues.md.
#
# WORKFLOW POSITION: Feature Workflow - Step 3c (Continuation)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end]                   │
#   │                                   │       │                             │
#   │                             [3b-handoff] ─┤                             │
#   │                                   │       │                             │
#   │                             [3c-continue] ┘ ◄── YOU ARE HERE            │
#   │                                                                         │
#   │  Can loop: 3c → 3b → 3c if multiple context refreshes needed            │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-3b-handoff → (new chat) → /feature-3c-continue → /feature-4-end
#                                             │
#                                             └─→ /feature-3b-handoff (if still incomplete)
#
# RELATED COMMANDS:
#   ← /feature-3b-handoff - Prepares plan for this continuation
#   → /feature-4-end      - Final step after implementation complete
#   → /feature-3b-handoff - If still incomplete, handoff again
#
# USAGE: /feature-3c-continue {planFile}
#   planFile: Path to the handoff-prepared plan.md file

When the user provides a string after this command, substitute it for {planFile}.  If no string is provided, determine the feature name from content.  There should have previously been an indication that a docs/plans/{featureName}/plan.md was in use, if so use that as {planFile}, otherwise indicate that 
/feature-3c-continue 
should be called with a reference to an existing plan.md file and do no more.

Indicate the determined {planFile} and {featureName}.

Using the established {planFile}:

Continue the implementation of the {planFile}.  Skip phases and steps which have been marked as completed (Filled checkboxes [X]), resuming the stage with incomplete steps.  As indicated in the {planFile}, fill the checkboxes as steps are complete and write the {planFile} file.  *It is important to write the plan file as it is used in subsequent steps*

As instructed in the {planFile}, do not stop, write any issues to issues.md next to the {planFile} file and keep going. **don't stop until done, unless an absolutely critical unresolvable error occurs**

After completing the plan, provide a summary of the implementation and an outline of any issues written to issues.md.    

After completing the above, indicate that the user should run
  /feature-4-end
to create documentation and commit the feature.
