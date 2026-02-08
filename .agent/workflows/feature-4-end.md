# feature-4-end: Finalizes feature with docs and commit (Step 4 of 4)
#
# OVERVIEW:
#   Completes the feature workflow by ensuring tests pass, updating/creating
#   documentation (overview.md, details.md, namespace READMEs), and committing
#   all changes with a descriptive message.
#
# WORKFLOW POSITION: Feature Workflow - Step 4 (Completion)
#   ┌─────────────────────────────────────────────────────────────────────────┐
#   │  FEATURE WORKFLOW                                                       │
#   │  ═══════════════                                                        │
#   │  [1-start] → [2-review] → [3a-implement] ─┬─→ [4-end] ◄── YOU ARE HERE  │
#   │                                   │       │      │                      │
#   │                             [3b-handoff] ─┤      └─→ /deploy (optional) │
#   │                                   │       │                             │
#   │                             [3c-continue] ┘                             │
#   └─────────────────────────────────────────────────────────────────────────┘
#
# SEQUENCE:
#   /feature-3a-implement (or 3c-continue) → /feature-4-end → [/deploy]
#
# RELATED COMMANDS:
#   ← /feature-3a-implement - Primary implementation path
#   ← /feature-3c-continue  - Resumed implementation path
#   → /deploy               - Optional: deploy after feature complete
#   ~ /documentation-update - Similar documentation update logic
#
# USAGE: /feature-4-end

Ensure unit tests exist or have been updated for functionality added in this session.  Ensure they pass.

If docs/app/overview.md does not exist, discover assets within this codebase and create docs/app/overview.md. Keep verbosity low using as few tokens as possible.
Otherwise if docs/app/overview.md exists read it and improve descriptions, integrate your high level learnings from this session and rewrite docs/app/overview.md.  Keep verbosity low using as few tokens as possible.

If docs/app/details.md does not exist, discover the main functionality, scripts, technology, projects and other important information about this application including the work done in this session and write to docs/app/details.md.  

If docs/app/details.md does exist then read in and integrate the details of the work done in this session and write docs/app/details.md.

For each source code file which was modified in this session, create or update the README.md within the namespace directory to describe functionality of the classes within the namespace, integrating learnings from this session.

Additionally stage all changes and commit currently modified files using 'context-update: ' along with an appropriate but terse commit message for work done within this session, minimize tokens and focus on what developers will need to know.