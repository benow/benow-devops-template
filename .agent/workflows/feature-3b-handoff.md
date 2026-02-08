# feature-3b-handoff: Prepares plan for context handoff (Step 3b - Optional)
#
# OVERVIEW:
#   Updates the plan file with accurate checkbox completion status, preparing
#   it for continuation in a new chat context. Use when implementation exceeds
#   the AI context limit and needs to be resumed with fresh context.
#
# WORKFLOW POSITION: Feature Workflow - Step 3b (Context Bridge)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end]                   │
#   │                                   │       │                             │
#   │                             [3b-handoff] ─┤ ◄── YOU ARE HERE            │
#   │                                   │       │                             │
#   │                             [3c-continue] ┘                             │
#   │                                                                         │
#   │  Use when: AI context is exhausted mid-implementation                   │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-3a-implement → (context exhausted) → /feature-3b-handoff
#                                                        │
#                              (new chat) → /feature-3c-continue → /feature-4-end
#
# RELATED COMMANDS:
#   ← /feature-3a-implement - Triggers handoff when context exhausted
#   → /feature-3c-continue  - Resumes implementation in new context
#
# USAGE: /feature-3b-handoff {planFile}
#   planFile: Path to the in-progress plan.md file

When the user provides a string after this command, substitute it for {planFile}.  If no string is provided, determine the feature name from content.  There should have previously been an indication that a docs/plans/{featureName}/plan.md was in use, if so use that as {planFile}, otherwise indicate that 
/feature-3b-handoff 
should be called with a reference to an existing plan.md file and do no more.

Ensure the {planFile} is up to date with checkboxes for all completed steps/phases.  rewrite the {planFile}.

Indicate that the implementation should be continued in a new context with:
/feature-3c-continue {planFile}
and do nothing more.