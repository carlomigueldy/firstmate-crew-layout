# Evidence

All sources were read on **2026-11-29**. Figures drift as models, prices and benchmarks change; when you update one, change its read date too (see [CONTRIBUTING.md](../CONTRIBUTING.md)).

## Evidence tags

| Tag | Meaning |
|---|---|
| **V** | Vendor-reported (Anthropic docs, announcements, engineering posts) |
| **I** | Independent third party |
| **D** | Derived in this repo from V or I figures (arithmetic, scaling) |
| **U** | Unverified, relayed second-hand, or undocumented |

## Sources

| Id | Source | Tag | Read | Used for |
|---|---|---|---|---|
| S1 | [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) | V | 2026-11-29 | Model IDs, context, max output, positioning, API default effort |
| S2 | [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) | V | 2026-11-29 | Model fit |
| S3 | [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) | V | 2026-11-29 | Older models' status |
| S4 | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) | V | 2026-11-29 | $/MTok, cache, batch, Haiku >100K tier |
| S5 | [Effort (API)](https://platform.claude.com/docs/en/build-with-claude/effort) | V | 2026-11-29 | Level semantics, start levels, `low` risks |
| S6 | [Adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) | V | 2026-11-29 | Thinking tokens bill as output |
| S7 | [Claude Code model configuration](https://code.claude.com/docs/en/model-config) | V | 2026-11-29 | Claude Code default effort, precedence, `max` warning, aliases |
| S8 | [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) | V | 2026-11-29 | Frontmatter `model`/`effort`, inheritance, 20 concurrent, depth 3, when to use |
| S9 | [Claude Code dynamic workflows](https://code.claude.com/docs/en/workflows) | V | 2026-11-29 | Size guideline, opt-in rules, caps, `Large workflow` banner, cost |
| S10 | [Claude Code environment variables](https://code.claude.com/docs/en/env-vars) | V | 2026-11-29 | `CLAUDE_CODE_SUBAGENT_EFFORT`, `_MODEL`, `_MODEL_FORCE` scope |
| S11 | [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams) | V | 2026-11-29 | Team token cost |
| S12 | [Claude Code fast mode](https://code.claude.com/docs/en/fast-mode) | V | 2026-11-29 | Fast mode pricing and billing |
| S13 | [Opus 5.5 announcement](https://www.anthropic.com/claude-opus-5-5) (2026-09-22) | V | 2026-11-29 | Opus positioning |
| S14 | [Opus 5.5 what's new](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5) | V | 2026-11-29 | Thinks more at `xhigh`/`max` |
| S15 | [Sonnet 5.5 announcement](https://www.anthropic.com/claude-sonnet-5-5) (2026-09-28) | V | 2026-11-29 | Sonnet fit, weaker open-ended judgment, lower at `max` |
| S16 | [Haiku 5.5 announcement](https://www.anthropic.com/claude-haiku-5-5) (2026-10-07) | V | 2026-11-29 | Haiku fit, Terminal-Bench 4.0 |
| S17 | Artificial Analysis model pages, index v5.0.2: [Opus](https://artificialanalysis.ai/models/claude-opus-5-5), [Sonnet](https://artificialanalysis.ai/models/claude-sonnet-5-5), [Haiku](https://artificialanalysis.ai/models/claude-haiku-5-5) | I | 2026-11-29 | Index per effort, minutes per task, `max` cost per task |
| S18 | Artificial Analysis articles: [Opus 5.5](https://artificialanalysis.ai/articles/claude-opus-5-5), [Sonnet 5.5](https://artificialanalysis.ai/articles/claude-sonnet-5-5), [Index v5](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) | I | 2026-11-29 | Verbosity, version context |
| S19 | CodeRabbit: [Opus 5.5 review](https://www.coderabbit.ai/blog/opus-5-5-model-review), [Sonnet 5.5 review](https://www.coderabbit.ai/blog/sonnet-5-5-model-review) | I | 2026-11-29 | Hard-case review recall and precision (13 cases) |
| S20 | Sonar: [Opus 5.5 evaluation](https://www.sonarsource.com/blog/claude-opus-5-5-an-evaluation/) | I | 2026-11-29 | Code quality, issue density |
| S21 | [Hands-on Sonnet 5.5 review](https://thomas-wiegold.com/blog/claude-sonnet-5-5-review/) | I | 2026-11-29 | n=1 per task comparison |
| S22 | Aggregators: [claudefa.st](https://claudefa.st/blog/models/claude-sonnet-vs-opus), [codersera](https://codersera.com/blog/claude-sonnet-5-5-vs-opus-5-5-2026/) | U | 2026-11-29 | Relayed Terminal-Bench 4.0 by effort |
| S23 | [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (2025-06-13) | V | 2026-11-29 | 15x token multiple, parallelism limits for coding |
| S24 | [Building multi-agent systems: when and how](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) (2026-01-23) | V | 2026-11-29 | 3-10x tokens, "start with the simplest approach" |
| S25 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (2024-12-19) | V | 2026-11-29 | Simplicity first |

## Key figures

AA index · minutes per task · estimated $ per task [I S17; $ below `max` is D].

| Effort | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
|---|---|---|---|
| low | 35 · 2.9 · $0.97 | 26 · 2.6 · $0.64 | 19 · 2.2 · $0.04 |
| medium | 48 · 6.9 · $1.96 | 31 · 3.7 · $0.88 | 25 · 4.0 · $0.07 |
| high | 52 · 9.2 · $2.58 | 41 · 7.0 · $1.64 | 30 · 6.5 · $0.12 |
| xhigh | 58 · 15.6 · $4.65 | 50 · 14.1 · $3.32 | 35 · 9.8 · $0.21 |
| max | 59 · 24.7 · $10.04 | 55 · 30.9 · $10.02 | 37 · 15.2 · $0.41 |

Output tokens relative to `medium` (Opus · Sonnet · Haiku) [I S17, D]: low 0.50 · 0.72 · 0.57; high 1.32 · 1.86 · 1.70; xhigh 2.38 · 3.78 · 2.87; max 5.13 · 11.4 · 5.65.

Default effort when none is passed [V S1, S7]:

| Model | API default | Claude Code default |
|---|---|---|
| Opus 5.5 | `medium` | `medium` |
| Sonnet 5.5 | `high` | `medium` |
| Haiku 5.5 | `medium` | `medium` |

Your own Claude settings (`effortLevel`, `modelSettings`, `CLAUDE_CODE_EFFORT_LEVEL`) can override these; the env var wins over everything [V S7].

Code review, hard cases [I S19]: Opus 5.5 Standard 8/13 at 66.7% precision, Max 10/13 at 52.0%; Sonnet 5.5 6/13, with four cases defeating every Sonnet run.

Relayed Terminal-Bench 4.0, Opus vs Sonnet [U S22]: medium 57.6% vs 28.8%; high 64.2% vs 43.0%; max 64.8% vs 70.6%. Not found on any Anthropic page.

Workflow caps [V S9]: 16 concurrent agents by default, 1,000 agents per run, `Large workflow` banner above 25 agents or 1.5M projected tokens. Subagents: 20 concurrent by default, nesting depth 3 [V S8].

## How the derived numbers were made

- Per-task $ below `max`: AA's published `max` cost scaled by each level's output-token ratio. Checked once: Opus `low` derived $0.97 vs published $0.98.
- Workflow costs: per-agent unit cost × agent count, e.g. 6 × 0.07 + 2 × 0.88 + 1 × 2.58 = $4.76. Each agent counts as one benchmark-sized task.
- Token estimates for workflows use 60K tokens per agent, the ratio implied by the `Large workflow` thresholds (1.5M / 25). That is a product threshold, not a measurement.

## Uncertainty

- The AA index is a general task mix, not your workload. Confidence in model-vs-model conclusions is moderate.
- Vendor benchmarks compare models at each model's chosen effort, so vendor rows are not like-for-like.
- Independent coding-review data is small (13 hard cases) and one hands-on review is n=1 per task.
- AA numbers drift between index versions (for example, Opus 5.5 `max` was 58 under an earlier version and 59 under v5.0.2).
- Model system cards were not read (too large for the fetch tooling used), so no safety-level statements are included.
- Whether a workflow script's `agent()` accepts per-stage `model` and `effort` is shown in Claude Code's tool description but not on the public workflows page. Pilot before relying on it.
- Whether a brief relayed by a supervisor counts as the user's explicit workflow opt-in is not documented. The docs say the `ultracode` keyword counts only in a prompt the user types; this layout treats a brief that quotes the user's own words as the opt-in, conservatively.
- Retries, re-runs after a rejected verify, and prompt-cache savings are not in the cost tables.
- Real fleet cost per merged PR (rework, validation loops) has not been measured.
- On Bedrock, Google Cloud or other providers, the `sonnet`/`haiku` aliases may resolve to older models [V S7]; use full model IDs.
