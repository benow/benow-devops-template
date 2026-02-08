# debt-1-discover: Analyzes and documents technical debt (Step 1 of 2)
#
# OVERVIEW:
#   Examines the project for technical debt including code smells, outdated
#   patterns, missing tests, and maintainability issues. Classifies and
#   prioritizes findings to an output file with resolution recommendations.
#
# WORKFLOW POSITION: Debt Workflow - Step 1 (Entry Point)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  DEBT WORKFLOW                                                          │
#   │  ═════════════                                                          │
#   │  [1-discover] → [2-resolve] → (repeat until debt cleared)               │
#   │       ▲              │                                                  │
#   │       │              │                                                  │
#   │    YOU ARE           └─→ removes items from debt.md as resolved         │
#   │     HERE                                                                │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /debt-1-discover → /debt-2-resolve → (iterate until clean)
#
# RELATED COMMANDS:
#   → /debt-2-resolve - Next step: work through debt items
#   ~ /build          - May reveal debt through test/build failures
#
# USAGE: /debt-1-discover [outputFile]
#   outputFile: Optional. Defaults to docs/app/debt.md

This command may be provided with an {outputFile}, if not consider {outputFile} to be docs/app/debt.md.

Examine the project for technical debt and classify and prioritize to {outputFile}.  If {outputFile} exists, determine and remove debt which no longer applies and integrate current evaluation.

If there is no technical debt, remove {outputFile} and inform the user.  Otherwise if technical debt was found propose prioritized recommendations to resolve along with implementation difficulty.  Suggest that you and the user work to resolve technical debt with
/debt-2-resolve

