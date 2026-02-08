# documentation-update: Updates documentation with session learnings
#
# OVERVIEW:
#   Incrementally updates existing documentation with changes from the current
#   session. Merges new features, tech stack changes, and usage patterns into
#   details.md, overview.md, and namespace READMEs. Preferred over full
#   regeneration for routine updates.
#
# WORKFLOW POSITION: Documentation Workflow (Incremental Update)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  DOCUMENTATION WORKFLOW                                                 │
#   │  ══════════════════════                                                 │
#   │                                                                         │
#   │  [documentation-generate] ─── Full discovery and creation               │
#   │           │                   (use for new projects or regeneration)    │
#   │           │                                                             │
#   │  [documentation-update]   ─── Incremental session updates ◄── YOU ARE  │
#   │           │                   (use after feature work)         HERE     │
#   │           │                                                             │
#   │  Both produce: docs/app/details.md, docs/app/overview.md,               │
#   │                namespace README.md files, root README.md                │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-4-end → /documentation-update (if more detail needed)
#   (any session)  → /documentation-update
#
# RELATED COMMANDS:
#   ~ /documentation-generate - Full regeneration (use sparingly)
#   ← /feature-4-end          - Often handles doc updates automatically
#   ← /init-project           - References this for ongoing maintenance
#
# USAGE: /documentation-update

Update detailed project documentation in docs/app/details.md with learnings from this session including added/changed features, tech stack, usage, scripts within scripts/ and other details from this session, creating if it does not exist.

Read docs/app/details.md and reduce keeping only the essentials required to maintain the app including brief documentation on project structure.  How to use the scripts in scripts/.  Token usage should be at a minimum.  Write to docs/app/overview.md overwriting if exists.

Update the README.md in every namespace within the codebase, creating does exists.  It should describe the functionality within the namespace and reference sub-namespaces with single line description.

Merge the high level features and usage from this session as to used by a developer to README.md, creating if does not exist.