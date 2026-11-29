# Adoption decisions

Each choice is independent: adopt, adjust or skip it. Costs are the estimated $ per benchmark-sized task from [evidence.md](evidence.md), not measured fleet cost. Numbering follows the original research; D4 (an extra ceiling-model tier) was dropped from this layout.

| # | Choice | Cost | Quality | Recommendation |
|---|---|---|---|---|
| D1 | Raise unattended Sonnet workers from `low` to `medium` | ~+$0.24 per task (0.64 → 0.88), ~1.4x tokens and time | Index 26 → 31; avoids the early stops and skipped checks Anthropic documents for `low` | Adopt. Trivial renames and doc edits can stay `low` |
| D2 | Send cross-cutting or multi-step explicit work to Opus 5.5 `medium` instead of Sonnet | ~2.2x per task (0.88 → 1.96); Opus `low` (~$0.97) is a cheaper test | Index 31 → 48; fewer missed hard review cases | Trial first on 3-5 real tasks; keep Sonnet for narrow single-subsystem work |
| D3 | Ambiguous or over-30-minute hard work: Opus `high` → `xhigh`; keep `high` for bounded hard problems | ~1.8x tokens and time (2.58 → 4.65) | Index 52 → 58 | Trial first; this is the Principal/Staff split |
| D5 | Pin every Claude second mate explicitly, e.g. `mate <id>: claude claude-opus-5-5 medium` in `config/secondmate-harness` | None expected | None expected; stops drift if defaults change | Adopt |
| D6 | Helpers on Haiku 5.5 `medium` for multi-step sweeps, model set per helper; require verbatim quotes for load-bearing facts | ~$0.07 vs $0.04 per task | Fewer skipped checks | Adopt. Set the model per invocation, not with the force switch (D10) |
| D7 | Adopt the title ladder, with Senior meaning Opus `medium` and Sonnet `medium` as "Senior (scoped)" | Opus Senior ~$1.96 vs Sonnet ~$0.88; labels cost nothing | Index 48 vs 31 | Adopt. Renaming the scoped variant plain "Engineer" so "Senior" always means Opus is a naming choice |
| D8 | Workers run dynamic workflows only when their brief quotes the user's explicit opt-in; never set `ultracode` in settings workers read | Prevents an unbudgeted 9-30x token multiplier; each opted-in run is ~$2-$100 | Keeps workflows for audits, migrations, verify passes | Adopt |
| D9 | Keep workflow size `medium` (the default); require a pilot slice and the user's word before `large`; cap parallel subagents per worker at 5 | Medium tiered ~$5-$18; large ~$16-$100 | Large mostly adds coverage, not insight | Confirm. The size setting is global, so a per-task size belongs in that task's brief |
| D10 | Set subagent and workflow-stage model/effort per invocation, per definition or per stage; do not use `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`. Optionally set `CLAUDE_CODE_SUBAGENT_EFFORT=medium` | None | Verifiers and synthesizers keep Opus judgment | Adopt. FORCE applies to workflow agents too and ignores definition `model` fields |
| D11 | Check whether your own Claude settings pin a default effort per model (`effortLevel`, `modelSettings`, `CLAUDE_CODE_EFFORT_LEVEL`). A hidden `xhigh` on Sonnet, for example, makes every Sonnet worker launched without `--effort` cost ~$3.32 instead of ~$0.88 | Depends on what you find | Opus `high` (52, ~$2.58) beats Sonnet `xhigh` (50, ~$3.32) anyway | Adopt: always pass effort explicitly, and change your own settings yourself if needed. A supervisor should report these, not edit them |
| D12 | Ready-made subagent definition files per title (e.g. `senior-frontend-engineer` with model, effort and tools preset) | None at run time; one-time authoring | Consistent conventions and toolsets | Optional, after D7 settles. They live in user-level config, so the user decides |
| D13 | No tier above Principal: when Opus `xhigh` fails, split or re-scope the task, run a parallel check, or bring it to the user; never raise to `max` | `max` ~$10.04 vs `xhigh` ~$4.65 | +1 index point at `max`; `max` is "prone to overthinking" | Adopt |

## Quick picks

- **Lowest risk, no cost:** D1, D5, D6, D10, D11, D13.
- **Changes spend, try first:** D2, D3 (run 3-5 representative tasks each way and compare tokens and rework cycles per merged PR).
- **Policy:** D7, D8, D9.
- **Later:** D12.
