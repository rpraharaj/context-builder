---
name: load-context
description: Open the right existing layered context files for the current coding task (AGENTS.md, INDEX, matching L1 maps). Use when starting work in a repo that has .context/, or the user says load context, what should I read, /load-context, or which context map applies.
argument-hint: "<task or path>"
user-invocable: true
---

# Load context

Read existing files only. Do not generate (that is `build-context` / `map-context`).

## Steps

1. Root = git top-level or workspace.
2. Read `AGENTS.md` if present. `(unknown)` commands stay unknown.
3. Read `.context/INDEX.md` if present. Open at most three maps whose globs match the task or paths (prefer a package card, then a flow, then landmines/invariants).
4. If `.context/campaign.json` is `in_progress`, say so and point at `/build-context` to finish layers. Still load what exists.
5. If there is no `.context/` and no `AGENTS.md`, point at `/build-context`. Do not improvise an architecture brief.
6. If INDEX has no row for the area, point at `/map-context <area>`.

Then continue the user’s actual task with those files plus grep/read. Do not rewrite the maps as a new essay.

## Done

Name the files you opened. If a needed command is `(unknown)`, say that before you guess.
