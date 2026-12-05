# Insurance Panda Agent Skills

Public, installable [Agent Skills](https://agentskills.io/specification) maintained by [Insurance Panda](https://www.insurancepanda.com/) covering US auto insurance shopping, 2026 state minimum coverage requirements, and high-risk or teen driver coverage.

> **Disclosure:** Insurance Panda is an independent auto insurance comparison and driver education service—not an insurance company, licensed agency, or underwriter. Nothing in this repository is legal, financial, or binding underwriting advice.

## Included Skills

| Skill | Path | Summary |
| --- | --- | --- |
| `auto-insurance-shopping-checklist` | [`skills/auto-insurance-shopping-checklist/SKILL.md`](skills/auto-insurance-shopping-checklist/SKILL.md) | Step-by-step workflow for comparing quotes, weighing liability vs. full coverage, and setting renewal reminders. |
| `state-minimum-auto-insurance` | [`skills/state-minimum-auto-insurance/SKILL.md`](skills/state-minimum-auto-insurance/SKILL.md) | Looks up each state's 2026 minimum liability limits and required extras from a bundled table, with the official state source for every row. |
| `high-risk-and-teen-drivers` | [`skills/high-risk-and-teen-drivers/SKILL.md`](skills/high-risk-and-teen-drivers/SKILL.md) | Plain-English guidance for drivers with tickets, at-fault accidents, SR-22 filings, or newly licensed teens. |

## Plugin

[`plugins/insurance-panda-state-minimums`](plugins/insurance-panda-state-minimums) packages the state minimums skill together with its 2026 data table (all 50 states and D.C., each row with its official state source) as a plugin for Claude and for ChatGPT and Codex.

Install it in Claude Code:

```
/plugin install insurance-panda-state-minimums --marketplace insurance-panda/skills
```

## Usage

Copy any folder under `skills/` into your compatible client's local skills directory.

## Companion Resources

- **Car Insurance Comparison:** [`https://www.insurancepanda.com/car-insurance-comparison/`](https://www.insurancepanda.com/car-insurance-comparison/)
- **MCP Server Repository:** `insurance-panda/auto-insurance-mcp` on GitHub

## License

MIT License — see [`LICENSE`](LICENSE) for details.
