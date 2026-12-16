# Kodepandai Antigravity Plugins (`agy-plugins`)

Open-source plugins for [Google Antigravity](https://antigravity.google) (`agy`).

## Available Plugins

### `senior-advisor`
Enforces agent humility and automatic escalation to a read-only **Senior Staff Engineer & Architect** advisor subagent whenever the primary agent is stuck, uncertain about root causes, or making high-risk architectural changes.

Includes:
- **Rule** (`rules/AGENTS.md`): Always-on boundary & escalation policy.
- **Skill** (`skills/senior-advisor/SKILL.md`): Step-by-step protocol to define and invoke the `senior-advisor` subagent (`Model: "pro"`, read-only).

## Installation

Install directly from GitHub with `agy plugin install`:

```bash
agy plugin install https://github.com/kodepandai/agy-plugins/tree/main/plugins/senior-advisor
```

Or install from a local clone:

```bash
git clone https://github.com/kodepandai/agy-plugins.git
agy plugin install ./agy-plugins/plugins/senior-advisor
```

You can also validate any plugin before installing:

```bash
agy plugin validate https://github.com/kodepandai/agy-plugins/tree/main/plugins/senior-advisor --strict
```

## License

MIT — see [LICENSE](./LICENSE).
