# debt-2-resolve: Collaboratively resolves technical debt items (Step 2 of 2)
#
# OVERVIEW:
#   Reads the debt file and works with the user to resolve items in priority
#   order. Removes resolved items from the file. Deletes the file entirely
#   when all debt is cleared.
#
# WORKFLOW POSITION: Debt Workflow - Step 2 (Resolution Loop)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  DEBT WORKFLOW                                                          │
#   │  ═════════════                                                          │
#   │  [1-discover] → [2-resolve] ─┬─→ (debt cleared, file removed)           │
#   │                      ▲   │   │                                          │
#   │                      │   │   └─→ continue resolving next item           │
#   │                   YOU ARE│                                              │
#   │                    HERE  └─→ /debt-1-discover (re-scan if needed)       │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /debt-1-discover → /debt-2-resolve → (iterate) → debt.md removed
#
# RELATED COMMANDS:
#   ← /debt-1-discover - Creates/updates the debt file this command processes
#   → /build           - Verify fixes don't break anything
#   → /deploy          - Commit debt fixes when ready
#
# USAGE: /debt-2-resolve [outputFile]
#   outputFile: Optional. Defaults to docs/app/debt.md

This command may be provided with an {outputFile}, if not consider {outputFile} to be docs/app/debt.md.

Read the {outputFile} and work with the user to sequentially resolve debt in prioritized order as found in the {outputFile}.  As debt is resolved, remove from the {outputFile}.  If there is no more to resolve, remove {outputFile} and inform the user.



