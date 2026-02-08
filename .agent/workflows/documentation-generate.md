# documentation-generate: Creates comprehensive project documentation from scratch
#
# OVERVIEW:
#   Discovers project structure and functionality, then generates complete
#   documentation suite: details.md (comprehensive), overview.md (essential),
#   and README.md files for each namespace. Use for initial documentation or
#   full regeneration.
#
# WORKFLOW POSITION: Documentation Workflow (Full Generation)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  DOCUMENTATION WORKFLOW                                                 │
#   │  ══════════════════════                                                 │
#   │                                                                         │
#   │  [documentation-generate] ─── Full discovery and creation               │
#   │           │                   (use for new projects or regeneration)    │
#   │           │                                                             │
#   │  [documentation-update]   ─── Incremental session updates               │
#   │           │                   (use after feature work)                  │
#   │           │                                                             │
#   │  Both produce: docs/app/details.md, docs/app/overview.md,               │
#   │                namespace README.md files, root README.md                │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /init-project → /documentation-generate (initial)
#   (any time)    → /documentation-generate (full refresh)
#
# RELATED COMMANDS:
#   ~ /documentation-update - Incremental update (preferred after features)
#   ← /init-project         - May trigger initial documentation
#   ~ /feature-4-end        - Contains similar doc update logic
#
# USAGE: /documentation-generate

Discover project functionality and write detailed project documentation including feature summary, tech stack, usage, scripts within scripts/ and other important details to docs/app/details.md, merging if it exists.

Read docs/app/details.md and reduce keeping only the essentials required to maintain the app including brief documentation on project structure.  How to use the scripts in scripts/.  Token usage should be at a minimum.  Write to docs/app/overview.md overwriting if exists.

Create a README.md for every namespace within the codebase, merging if exists.  It should describe the functionality within the namespace and reference sub-namespaces with single line description.

Write the high level features and usage as used by a developer to README.md, merging if exists.