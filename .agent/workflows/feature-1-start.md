# feature-1-start: Begins planning a new feature (Step 1 of 4)
#
# OVERVIEW:
#   Initiates the feature development workflow by collaborating with the user
#   to define requirements, usage examples, and tech stack. Creates a plan file
#   at docs/plans/{featureName}/plan.md for subsequent steps.
#
# WORKFLOW POSITION: Feature Workflow - Step 1 (Entry Point)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end]                   │
#   │      ▲                          │         │                             │
#   │      │                    [3b-handoff] ───┤                             │
#   │      │                          │         │                             │
#   │      │                    [3c-continue] ──┘                             │
#   │      │                          │                                       │
#   │      └──────────────────────────┘ (if context exhausted)                │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-1-start → /feature-2-review → /feature-3a-implement → /feature-4-end
#
# RELATED COMMANDS:
#   → /feature-2-review - Next step: review and refine the plan
#
# USAGE: /feature-1-start {featureName} [description]
#   featureName:  Required. Terse name (e.g., "auth", "caching", "export-pdf")
#   description:  Optional. Initial implementation details

Text should follow this command.  If no text is present, request that the user runs
/feature-1-start {featureName}
where {featureName} is a terse name for the feature to be implemented, ie tests, processing or some other short description.  Do nothing more.

If text is provided, substitute the text immediately after the command to make it lower case and with spaces replaced with dashes.  Use the substituted value as {featureName} in the following.  Further text may be provided, if so use it as the {implementationPlan}

Ask the user to:
- change to agent mode 
- if no {implementationPlan} is provided, work with the user to establish an {implementationPlan}
  - describe the feature, primary function
  - provide an example of usage, if possible
  - provide additional tech stack requirements, if any
  - refine the plan for completeness
- write the {implementationPlan} to 
  docs/plans/{featureName}/plan.md
- change to another good model (ie Auto or Opus4.5) in a new chat and perform a 
  /feature-2-review docs/plans/{featureName}/plan.md

*It is very important to write docs/plans/{featureName}/plan.md as it is used in future steps and for history*