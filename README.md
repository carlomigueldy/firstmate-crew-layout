# Firstmate crew layout for Claude

A crew layout for [firstmate](https://github.com/kunchenguid/firstmate): a professional title ladder that maps each kind of work to a Claude model and effort level, a discipline matrix, and rules for when a worker should stay inline, spawn subagents, or run a dynamic workflow.

It is for anyone running firstmate (or a similar supervisor) with Claude Code workers who wants a shared vocabulary ("send a Staff Backend Engineer") instead of picking `--model` and `--effort` by feel each time.

> **Read date: 2026-11-29.** Every number below comes from a linked source read on that date. Prices, defaults and benchmark scores drift; check [docs/evidence.md](docs/evidence.md) before relying on a figure, and [open a PR](CONTRIBUTING.md) when one changes.

- **Adopt it:** paste [SETUP_PROMPT.md](SETUP_PROMPT.md) into your firstmate. It reads your config, proposes a plan, and writes nothing until you approve.
- **Why each choice:** [docs/decisions.md](docs/decisions.md) (adoption choices with cost/quality trade-offs).
- **Sources and limits:** [docs/evidence.md](docs/evidence.md).
- **Example dispatch file:** [docs/examples/crew-dispatch.json](docs/examples/crew-dispatch.json).

## The models

Three models are used. Each has a 1M-token context window and 128K max output ([models overview][s-models]).

| Model | API ID | $/MTok in / out | Best at | Weak spots |
|---|---|---|---|---|
| Opus 5.5 | `claude-opus-5-5` | $4 / $20 ([pricing][s-pricing]) | Anthropic's "start here" model: long agentic coding, migrations, audits, judgment, coordinating helpers ([models overview][s-models], [Opus 5.5 announcement][s-opus]) | Thinks heavily at `xhigh` and `max` ([what's new][s-opus-new]) |
| Sonnet 5.5 | `claude-sonnet-5-5` | $2 / $10 ([pricing][s-pricing]) | "Well-scoped everyday tasks, fixing bugs, polished documents" ([Sonnet 5.5 announcement][s-sonnet]) | "Opus 5.5 remains clearly stronger at complex, open-ended work" ([same][s-sonnet]); scores lower at `max` than `xhigh` |
| Haiku 5.5 | `claude-haiku-5-5` | $0.10 / $0.50 for prompts ≤100K, 5x above ([pricing][s-pricing]) | High-volume helper work: fetching, extraction, classification, subagents ([Haiku 5.5 announcement][s-haiku]) | Weak at complex agentic coding: Terminal-Bench 4.0 39.2% vs Sonnet 70.6% ([same][s-haiku]); skips checks at `low` in long prompts ([effort][s-effort]) |

Fable 5.2 (the vendor's ceiling model) is deliberately left out: this layout tops out at Opus 5.5 `xhigh`. See [D13](docs/decisions.md#d13-no-tier-above-principal).

## Effort: quality vs cost

Independent index score and estimated $ per task, from [Artificial Analysis][s-aa] (index v5.0.2). Costs below `max` are **derived** by scaling AA's published `max` cost by each level's output-token ratio: indicative, not published.

| Effort | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
|---|---|---|---|
| low | 35 · $0.97 | 26 · $0.64 | 19 · $0.04 |
| medium | 48 · $1.96 | 31 · $0.88 | 25 · $0.07 |
| high | 52 · $2.58 | 41 · $1.64 | 30 · $0.12 |
| xhigh | **58 · $4.65** | 50 · $3.32 | 35 · $0.21 |
| max | 59 · $10.04 | 55 · $10.02 | 37 · $0.41 |

What it shows:

- `max` is never worth it: on Opus, +1 point for about 2.2x the tokens of `xhigh`. Claude Code itself calls it "prone to overthinking" ([model config][s-cc-model]).
- Sonnet saves money only at `low`/`medium`. Opus `medium` (48, ~$1.96) beats Sonnet `high` (41, ~$1.64).
- Opus's knee is `medium` to `xhigh` (+10 points for about 2.4x the tokens).
- Claude Code defaults all three models to `medium` when `--effort` is omitted ([model config][s-cc-model]), but your own settings can override that. Always pass effort explicitly.

## Title ladder

Seniority sets the model and effort; discipline sets the specialty. A title is a label your firstmate maps onto `--model`/`--effort` at dispatch (or onto `model`/`effort` frontmatter for a subagent). It changes no tool.

| Title | Model · effort | Assign when | Owns |
|---|---|---|---|
| **Engineering Manager** (firstmate) | Opus 5.5 · `medium`; raise one turn (`ultrathink`) for hard dispatch or merge judgment | Always: the user's single point of contact | Intake, routing, dispatch, supervision, merge authority; no project edits |
| **Tech Lead** (second mate) | Opus 5.5 · `medium`, pinned explicitly | A persistent domain home that supervises its own crew | That domain's backlog, dispatch inside its scope, reports back |
| **Principal Engineer** | Opus 5.5 · `xhigh` | Ambiguous investigation or design, work expected over 30 minutes, migrations, cross-cutting redesign; escalation when Staff falls short | The hardest calls and final technical judgment on a task |
| **Staff Engineer** | Opus 5.5 · `high` | Bounded hard problems: bug fixes in existing code, planning, scouts with a defined question, standalone code review or audit | Hard but bounded problems end to end; may run an approved workflow |
| **Senior Engineer** | Opus 5.5 · `medium` | Normal ship work: multi-step, cross-cutting, anything needing judgment; unattended runs | A task or PR in their discipline, owned to ready |
| **Senior Engineer (scoped)** | Sonnet 5.5 · `medium` (never `low` unattended) | Single-subsystem work with explicit acceptance criteria; doc edits; bug fixes with a clear repro | Same as Senior, narrow scope; never risky changes or review |
| **Associate Engineer** | Haiku 5.5 · `medium`; `low` only for a one-page fetch or classification | Subagents and helpers: fetching, searches, log and test triage, first-pass summaries | A bounded sweep returning verbatim quotes; never the sole author of a delivery |

Why these points: Opus `xhigh` is the knee (58 vs 52 at `high`, [AA][s-aa]) and Anthropic's level for agentic work over 30 minutes ([effort][s-effort]). Senior defaults to Opus because at `medium` it scores 48 vs Sonnet's 31 for ~$1.96 vs ~$0.88 ([AA][s-aa]), and caught 8/13 vs 6/13 hard review cases ([CodeRabbit Opus][s-cr-opus], [CodeRabbit Sonnet][s-cr-sonnet]). Anthropic starts Sonnet at `medium` for well-specified agentic coding ([effort][s-effort]). Haiku "pairs well with Opus 5.5 and Sonnet 5.5 as a subagent" ([Haiku 5.5][s-haiku]).

There is no tier above Principal. If an `xhigh` attempt fails, split or re-scope the task, run a parallel check, or bring it to the user. Never raise to `max`.

## Discipline matrix

Every discipline uses the same ladder. Discipline is assignment guidance and a brief preamble (tools, conventions), not a different model. The task lists are judgment, not benchmark-backed: no benchmark splits by discipline.

| Discipline | Associate | Senior (scoped variant in brackets) | Staff | Principal |
|---|---|---|---|---|
| **Frontend / UI** | Find components and usages, collect console and accessibility output, screenshot sweeps | Build or fix a component or page, responsive fixes, visual-regression triage [one component with a clear spec] | Design-system changes, bounded cross-app UI refactors, performance or accessibility fixes with a target | New product surface from an open brief; ambiguous UI architecture |
| **Backend / API & data** | Map endpoints and call sites, summarize slow-query and log output, schema diff listings | Endpoint or service change, data-model addition, bug fix with repro; Opus preferred for data integrity [single-handler changes] | Bounded migrations, cross-service API changes, production bug fixes | System redesign, ambiguous production diagnosis, security-sensitive data paths |
| **DevOps / infra & release** | Read CI logs and extract failures, list config drift, fetch release notes | CI and workflow fixes, release scripts, deploy config; Opus default (high blast radius) [isolated script edits] | Bounded pipeline changes, multi-environment release changes | Pipeline redesign, incident-style diagnosis, platform migration planning (destructive steps still need the user) |
| **QA / test & code review** | Run suites and summarize failures, find flaky-test candidates, collect repro steps | Write and fix tests, reproduce bugs; review deliverables at `high`, Opus only [none for review] | Test strategy, flaky-suite root cause, requested audits of bounded changes | Requested security or large-change audits at `xhigh` |

Titles compose: "Staff Backend Engineer" = Opus 5.5 `high` with a backend brief. Ordinary code review stays with each project's own validation gates; the QA review cells cover audits you ask for. Review uses `xhigh` at most, not `max`: CodeRabbit's Opus Max caught 10/13 hard cases but at 52.0% precision vs 66.7% at Standard ([CodeRabbit Opus][s-cr-opus]).

## Inline, subagents, or a workflow

Start at the top; move down only when the trigger is met. Anthropic: "start with the simplest approach that works"; multi-agent costs 3-10x the tokens of a single agent ([building multi-agent systems][s-ma-when]).

| Option | Use when | Who starts it | Spawned agents get | Avoid |
|---|---|---|---|---|
| **Inline** | Quick targeted change; back-and-forth; steps that share context; latency matters | The worker, always | n/a | Spawning "to be safe" ([subagents][s-cc-sub]) |
| **One subagent** | A side task would flood context (test runs, logs, doc fetches, wide searches); a self-contained job returning a summary; a fresh-eyes check of your own work | The worker | Associate for fetches and sweeps; Senior of the discipline for verification (review at `high`) | A subagent for a 2-line edit; Haiku for judgment; inheriting Principal `xhigh` by default |
| **2-5 in parallel** | Independent breadth-first questions or modules, no shared state, each with a clear goal and output format | The worker; more than 5 goes back to the firstmate | Associates for sweeps, Seniors per module, Staff for a hard synthesis | Parallel edits to the same files; vague delegations ([multi-agent research][s-ma-research]) |
| **Dynamic workflow** | The script's structure is the value: loop over many items, fan-out then verify, judge panels, discover until dry ([workflows][s-cc-wf]) | **Only on the user's explicit opt-in**, quoted in the worker's brief; a worker never starts one on its own | Set per stage: discovery = Associate, per-item = Senior, verify = Staff, synthesis = Staff (Principal only if ambiguous) | Workflows for one-subagent jobs; every stage inheriting Principal `xhigh`; large size without a pilot |
| **Hand back** | The work needs its own branch, PR or validation run, or a bigger fan-out than allowed | The worker asks; the firstmate dispatches | A separate worker at the right title | A worker building its own long-lived crew |

Agent teams (peer sessions that message each other) are not used: firstmate already plays that role, and teams use "significantly more tokens" ([agent teams][s-cc-teams]).

Two traps:

- **Inheritance.** Subagents and workflow agents inherit the session's model and effort unless something assigns one ([subagents][s-cc-sub]). Set them per invocation or per stage.
- **The force switch.** `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` also applies to workflow agents and ignores the `model` field in agent definitions ([env vars][s-cc-env]), so it would flatten verifiers and synthesizers to the helper model. Do not use it for this layout.

## Workflow cost by size

Size is Claude Code's `workflowSizeGuideline`: advice, not a cap. Small is fewer than 5 agents, medium fewer than 10, large fewer than 50; default `medium` ([workflows][s-cc-wf]). Per-agent costs are the derived [AA][s-aa] estimates above, counting each agent as one benchmark-sized task.

| Size | Agents | Tiered mix | Tiered | All Opus `medium` | All inherit Opus `xhigh` |
|---|---|---|---|---|---|
| Small | 4 | 3 Associate + 1 Senior | ~$2.17 | ~$7.84 | ~$18.60 |
| Medium | 9 | 6 Associate + 2 Senior (scoped) + 1 Staff | ~$4.76 | ~$17.64 | ~$41.85 |
| Large | 49 | 40 Associate + 6 Senior (scoped) + 3 Staff | ~$15.82 | ~$96.04 | ~$227.85 |

The right-hand column is the failure mode to avoid: a Principal worker running a workflow with no per-stage settings. Retries, re-runs after a rejected verify, and cache savings are not modeled. Claude Code shows a `Large workflow` banner above 25 agents or 1.5M projected tokens, and runs count toward your plan's usage limits ([workflows][s-cc-wf]).

## Evidence and its limits

| Solid | Soft |
|---|---|
| Prices, context sizes, defaults and effort semantics: Anthropic's own docs (vendor) | Quality scores: one independent index, a general task mix, not your workload ([AA][s-aa]) |
| Effort scores and per-task times across all three models: one independent benchmark | Costs below `max` are scaled estimates, checked only on Opus `low` ($0.97 derived vs $0.98 published) |
| Workflow size thresholds, caps and opt-in rules: Claude Code docs | Independent code-review data is small: 13 hard cases ([CodeRabbit][s-cr-opus]) |
| | Whether workflow stages accept per-stage `model`/`effort` is not on the public docs page; pilot first |
| | Fleet cost per merged PR (rework, validation loops) has not been measured |

Vendor-reported figures compare each model at its own chosen effort, so they are not like-for-like. Full source list, evidence tags and open questions: [docs/evidence.md](docs/evidence.md). Open follow-ups are tracked as [issues](https://github.com/carlomigueldy/firstmate-crew-layout/issues).

## Adopt it with firstmate

1. Open your firstmate session.
2. Paste the prompt from [SETUP_PROMPT.md](SETUP_PROMPT.md) (full setup or the vocabulary-only variant).
3. Review the plan it proposes and approve, change or decline each part.

The prompt makes your firstmate read its own `docs/configuration.md` for the current schema, inspect your existing config first, and write nothing until you approve. It never edits account pins or your personal Claude settings, and never turns on workflows or `ultracode` for you.

Not on firstmate? The ladder and rules still work as plain vocabulary in any supervisor's briefs or in Claude Code subagent definitions.

## Adapt and contribute

- **Adapt:** change the model or effort behind a title, not the title. Disciplines can be added (mobile, data science, security) without touching the ladder.
- **Other harnesses:** the ladder is harness-neutral; only the model/effort column is Claude-specific. Mappings for other harnesses are welcome.
- **Contribute:** see [CONTRIBUTING.md](CONTRIBUTING.md). Any changed number needs a source link and a read date.

## License

[MIT](LICENSE).

[s-models]: https://platform.claude.com/docs/en/about-claude/models/overview
[s-pricing]: https://platform.claude.com/docs/en/about-claude/pricing
[s-effort]: https://platform.claude.com/docs/en/build-with-claude/effort
[s-cc-model]: https://code.claude.com/docs/en/model-config
[s-cc-sub]: https://code.claude.com/docs/en/sub-agents
[s-cc-wf]: https://code.claude.com/docs/en/workflows
[s-cc-env]: https://code.claude.com/docs/en/env-vars
[s-cc-teams]: https://code.claude.com/docs/en/agent-teams
[s-opus]: https://www.anthropic.com/claude-opus-5-5
[s-opus-new]: https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5
[s-sonnet]: https://www.anthropic.com/claude-sonnet-5-5
[s-haiku]: https://www.anthropic.com/claude-haiku-5-5
[s-aa]: https://artificialanalysis.ai/models/claude-opus-5-5
[s-cr-opus]: https://www.coderabbit.ai/blog/opus-5-5-model-review
[s-cr-sonnet]: https://www.coderabbit.ai/blog/sonnet-5-5-model-review
[s-ma-when]: https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them
[s-ma-research]: https://www.anthropic.com/engineering/multi-agent-research-system
