# Insurance Panda: State Car Insurance Minimums

A small plugin that answers one question well: what car insurance does a US state require?

It carries a table of the 2026 minimum liability limits for all 50 states and Washington, D.C., along with required extras such as personal injury protection and uninsured motorist coverage. Every row links to the official state source. The table was last checked on December 2, 2026.

## Use it

Ask in plain words:

- What car insurance does Texas require?
- What does 30/60/15 mean in California?
- Compare the minimums in Florida and New York.

The answer gives the limits in dollars, any required extras, a note where a state works differently (Florida, Michigan, New Hampshire, New Jersey, D.C.), and the official source link.

## Install

In Claude Code:

```
/plugin install insurance-panda-state-minimums --marketplace insurance-panda/skills
```

In Claude on the web or desktop, go to Customize, then Plugins, choose Add, then Add marketplace, and enter `https://github.com/insurance-panda/skills`.

## Data

The plugin reads only the table bundled with it. It has no MCP server, runs no code, makes no network calls and needs no account. It sends nothing to Insurance Panda or anyone else.

## Source

The table is the `state_minimums_2026` file from Insurance Panda's open dataset, [us-auto-insurance-data](https://github.com/insurance-panda/us-auto-insurance-data), version 2026.6.0.

This is an educational reference, not legal advice. Requirements change, so confirm the current rule with the state agency linked in each row. Insurance Panda is an independent car insurance comparison and education site. It is not an insurance company, agency or underwriter.

Questions or corrections: https://www.insurancepanda.com/contact-us/

## License

MIT. See [LICENSE](LICENSE).
