# Setup prompt

Copy one of the prompts below into your firstmate session. Both are plan-first: your firstmate proposes, you approve, and only then does it write.

## Full setup

```text
I want to adopt the Claude crew layout from https://github.com/carlomigueldy/firstmate-crew-layout
(README.md, docs/decisions.md, docs/examples/crew-dispatch.json). Set it up in this home as follows.

1. Read the current schema first. Open this home's docs/configuration.md and read the sections
   "Crew dispatch profiles (config/crew-dispatch.json)", "Choose the secondmate harness",
   "Worker account pin" and "Typed dispatch resolution". Use only keys and grammar documented
   there; if the layout repo's example disagrees with your docs, your docs win. Do not invent keys.

2. Inspect before proposing. Show me what exists today: config/crew-dispatch.json,
   config/secondmate-harness, config/crew-harness, and the effort fallback your harness
   adapter uses. Note that once config/crew-dispatch.json exists, crewmate and scout spawns
   need an explicit resolved harness; tell me what that changes for this home.

3. Propose a plan, as a diff or table, covering:
   a. Dispatch profiles mapping titles to harness, model and effort:
      Principal = claude-opus-5-5 xhigh, Staff = claude-opus-5-5 high,
      Senior = claude-opus-5-5 medium (default), Senior (scoped) = claude-sonnet-5-5 medium.
      Merge with any rules I already have instead of replacing them; list each conflict.
   b. Explicit second mate pins, e.g. `mate <id>: claude claude-opus-5-5 medium`, for each
      Claude second mate, so none runs on an implicit default effort.
   c. How you will name titles in briefs: put a line such as
      "Title: Staff Backend Engineer" in the brief's Firstmate spec, pick the title at intake,
      and pass the matching --model and --effort.
   d. Subagent and workflow rules for workers: inline by default; one subagent or 2-5 parallel
      subagents with per-invocation model and effort (Associate = Haiku 5.5 medium for sweeps);
      a dynamic workflow only when the brief quotes my explicit opt-in, with model and effort
      set per stage; never `max` effort; never CLAUDE_CODE_SUBAGENT_MODEL_FORCE.
   e. Anything in my own Claude settings that would override these choices (for example a
      default effort pinned per model in modelSettings). Report it; do not change it.

4. Ask me to approve before writing anything. I may approve parts of the plan.

5. Hard limits, even after approval:
   - Never edit account pins (config/claude-account, config/claude-accounts,
     config/pi-account, config/secondmate-accounts/) or my personal Claude settings files.
     Tell me the change and let me make it.
   - Never enable dynamic workflows, ultracode or a larger workflow size on my behalf.
   - Validate any JSON you write the way your docs describe (bootstrap / jq) before reporting.

6. Report what you changed: each file, the before and after, and how to undo it.
```

## Vocabulary only

For users who want the titles as shared language without changing any config.

```text
Adopt the title ladder from https://github.com/carlomigueldy/firstmate-crew-layout as vocabulary
only. Do not create or edit any config file. When I name a title (Principal, Staff, Senior,
Senior (scoped), Associate, optionally with a discipline such as "Staff Frontend Engineer"),
translate it at dispatch into the model and effort in that README's title ladder and name the
title in the brief. If my wording names no title, pick one at intake and tell me which. Never
use `max` effort, and never start a dynamic workflow unless I ask for one in my own words.
Summarize the ladder back to me in five lines so I know you have it.
```
