# feature-2-review: Reviews and refines a feature plan (Step 2 of 4)
#
# OVERVIEW:
#   Analyzes the plan file for missing specifications, inconsistencies, and
#   ambiguities. Collaborates with user to resolve issues and rewrites the
#   refined plan. Best run with a different AI model for fresh perspective.
#
# WORKFLOW POSITION: Feature Workflow - Step 2
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end]                   │
#   │                 ▲               │         │                             │
#   │                 │         [3b-handoff] ───┤                             │
#   │              YOU ARE            │         │                             │
#   │               HERE        [3c-continue] ──┘                             │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-1-start → /feature-2-review → /feature-3a-implement
#
# RELATED COMMANDS:
#   ← /feature-1-start     - Previous step: creates the initial plan
#   → /feature-3a-implement - Next step: execute the refined plan
#
# USAGE: /feature-2-review {planFile}
#   planFile: Path to plan.md (e.g., docs/plans/caching/plan.md)

This command should have been followed with a {planFile}.  Something like
docs/plans/{planName}/plan.md.  If no text was given, indicate that the user should run
/feature-2-review {planFile}
If the plan file does not exist, try using docs/plans/{planFile}/plan.md as the {planFile}.  

Once the {planFile} has been established.  Read the {planFile}
and find missing specifications, inconsistencies, ambiguities and offer suggestions.  Help the user resolve any issues.

*rewrite the {planFile}  once the plan has been refined.  It is important to write the {planFile} as it is used in subsequent steps.*

Indicate that once any issues are resolved the should:
- Start a new chat with in Agent mode with a good implementing AI model (Auto or Composer-1).
- run 
  /feature-3a-implement {planFile}
  which will implement the plan and create documentation and a README.md.


