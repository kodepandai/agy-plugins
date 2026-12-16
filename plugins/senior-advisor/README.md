# Senior Advisor (`senior-advisor`)

An Antigravity (`agy`) plugin that enforces agent humility and automatic escalation to a read-only **Senior Staff Engineer & Architect** subagent whenever the primary agent gets stuck, uncertain, or faces high-risk changes.

## Why Use This?

Primary coding agents can sometimes guess or brute-force fixes when they hit a wall. This plugin pairs an always-on boundary rule with a structured escalation skill so the primary agent stops, packages what it observed and tried, and consults a more senior read-only perspective (`Model: "pro"`).

## What's Included

- **Rule** (`rules/AGENTS.md`): Always-on escalation policy. Requires the primary agent to consult `senior-advisor` when:
  - 2 consecutive fix attempts fail or the root cause is unclear.
  - Modifying database schemas, auth/permissions, or performing cross-module refactors.
  - Code, docs, or requirements contradict each other.
- **Skill** (`skills/senior-advisor/SKILL.md`): Defines and invokes a read-only `senior-advisor` subagent (`Model: "pro"`) and supports follow-ups via `send_message`.

## Installation

```bash
agy plugin install https://github.com/kodepandai/agy-plugins/tree/main/plugins/senior-advisor
```

## Verify

```bash
agy plugin list
```

You should see `senior-advisor (enabled, 1.0.0)`.
