# OpenSpec Change Naming & Lifecycle Rules

When creating, proposing, planning, or archiving OpenSpec changes in any project, follow these change-naming prefix conventions:

## Change Name Prefixes

- **`milestone-<nn>-<slug>`** — Cross-change tracker (epic / roadmap).
  - **Purpose**: Records locked decisions, scope and out-of-scope items, maps child changes, and tracks completion criteria as a checklist.
  - **Proposal / Tasks**: State locked decisions, child change map, and milestone completion criteria. Each checklist item in `tasks.md` references a child change or a decision to be made.
  - **No Delta Specs**: Milestones do **not** carry their own delta specs; capability specs live in the child implementation changes.
  - **Archive Guard**: Never archive a `milestone-*` change before all of its child changes are completed/archived. Verify the child list in the milestone's `proposal.md` / `tasks.md` first.

- **`rollout-<nn>-<slug>`** — Non-code operational checklist for a release (e.g., production release, DB push, domain/env setup, backups, announcements, training).
  - **Purpose**: Tracks manual or external operational steps, not code changes.
  - **Proposal / Tasks**: State which implementation changes are being released and the expected completion evidence. Each task in `tasks.md` must specify an owner/PIC and completion evidence (date, link, or confirmation note).
  - **Archive Guard**: Never archive a `rollout-*` change until every operational task is marked complete with evidence.

- **No prefix** — Standard implementation change that carries delta specs.
