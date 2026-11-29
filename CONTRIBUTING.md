# Contributing

Issues and pull requests are welcome.

## Proposing a change

- **Small fixes** (typos, broken links): open a PR directly.
- **Layout changes** (a title's model or effort, a new rule, a new discipline): open an issue first describing the change, the evidence, and the cost/quality trade-off, then a PR.
- **Results from your own fleet** (tokens, cost per merged PR, rework cycles): very welcome as an issue, even informal. Say how many tasks and what kind.

## Updating numbers

Every number needs a source and a read date.

1. Link the source next to the number in `README.md`, and add or update its row in [docs/evidence.md](docs/evidence.md) with the URL, evidence tag (V, I, D, U) and read date (`YYYY-MM-DD`).
2. If a figure is derived, show the arithmetic in `docs/evidence.md`.
3. Update every place the figure appears (README tables, `docs/decisions.md`, cost-by-size table).
4. If the change flips a recommendation, say so in the PR description.

## Keep it generic

- No personal paths, usernames, account names, emails or private project names. Use made-up examples.
- Use only config keys documented in firstmate's own `docs/configuration.md`; link to it rather than copying its schema.
- Prefer tables over prose.

By contributing you agree your work is licensed under the [MIT License](LICENSE).
