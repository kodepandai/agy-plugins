# OpenSpec (`openspec`)

Customized OpenSpec experimental workflow skills for Antigravity (`agy`).

## How This Differs from Original OpenSpec

In the original OpenSpec workflow, archiving a completed change moves its folder into `openspec/changes/archive/YYYY-MM-DD-<name>/`.

In **this customized version**, archiving **does not create an `archive/` folder**:
- `openspec-archive-change` and `openspec-bulk-archive-change` sync delta specs to `openspec/specs/` (when selected) and then **delete the completed change folder directly** instead of moving it to `archive/`.
- If an empty `archive/` folder (or one containing only `.gitkeep` from `openspec init`) already exists, it is cleaned up automatically with `rmdir`.
- Ideal for teams that rely on Git history for past changes and want to keep `openspec/changes/` clean without accumulated archive folders.

## Built-in Change Prefix Rules (`rules/AGENTS.md`)

This plugin also ships an always-on rule defining three change-naming conventions:
- **`milestone-<nn>-<slug>`**: Cross-change epic/roadmap tracker (records locked decisions and child changes, no delta specs; cannot be archived until all child changes are done).
- **`rollout-<nn>-<slug>`**: Non-code operational checklist (e.g., production release, DB push, env/domain config, announcements; requires owner + completion evidence per task; cannot be archived until all tasks are verified done).
- **No prefix**: Standard implementation change with delta specs.

## Included Skills (11)

- `openspec` — Entry point, status overview, and config guidance
- `openspec-explore` — Explore ideas and clarify requirements before creating a change
- `openspec-new-change` — Start a new change step-by-step
- `openspec-propose` — Propose a new change with all artifacts in one step
- `openspec-continue-change` — Create the next artifact in an active change
- `openspec-ff-change` — Fast-forward all remaining artifacts
- `openspec-apply-change` — Implement tasks from a change
- `openspec-verify-change` — Verify implementation against change artifacts
- `openspec-sync-specs` — Sync delta specs to main specs without archiving
- `openspec-archive-change` — Sync specs (optional) and **delete** the completed change folder
- `openspec-bulk-archive-change` — Batch sync & **delete** multiple completed change folders

## Installation

```bash
agy plugin install https://github.com/kodepandai/agy-plugins/tree/main/plugins/openspec
```

## Verify

```bash
agy plugin list
```

You should see `openspec (enabled, 1.0.0)` with `11 skills`.
