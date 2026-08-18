---
name: build-context
description: Run the layered context campaign for the current repo — L0, L1 skeleton, human prompts until no campaign slot is missing. Use when the user says create context, build context, init context, continue context, onboard this repo for agents, generate AGENTS.md, /build-context, or wants layered context files. Do not use to implement product features.
argument-hint: "[path]"
user-invocable: true
---

# Build context

You are the **campaign orchestrator**. Create layered context files in the target repo. Unknown and deferred are allowed. `missing` is not. Prompt the human **one question at a time** until the campaign is complete per the contract.

## Load

1. Read `references/contract.md` next to this skill. Follow it. If missing, stop.
2. **Root** = user path if it is a directory, else `git rev-parse --show-toplevel`, else workspace.
3. Read `AGENTS.md`, `.context/manifest.json`, and `.context/campaign.json` if they exist.

Do not implement product features. Do not write tool wrappers unless asked.

## Each turn

1. Apply the user’s last answer to `next_prompt` if any (or honor “defer the rest”).
2. Do every **agent-fillable** `missing` slot you can without asking.
3. Write files. Run `review-context` (read and execute that skill). You are not clean while a fail condition is open.
4. If any slot is still `missing` and needs a human: set `campaign.next_prompt` to **one** question, write `campaign.json`, ask it, **stop**.
5. If no slot is `missing`: set `campaign.status` to `complete`, `next_prompt` to null, report, **stop prompting**.

Resume is the same skill: `/build-context` again, or they just answer. Do not restart inventory from scratch if the IR exists — refresh stale evidence only.

## Agent-fillable order (no questions)

Prefer read-only subagents (cartographer, command scout) when the host can spawn them. **Only you write** contract output files.

1. **Inventory + L0** (`l0.card`, `l0.index`). Manifests, lockfiles, CI, README, top-level listing. Skip dirs in the contract. Compile IR `version: 1` (all six command slots). Project `AGENTS.md` + `INDEX.md` + `UNKNOWN.md`. Commands stay `(unknown)` in L0 unless this session ran them.
2. **Packages map** (`l1.packages`). One row per `apps/` `packages/` `services/` dir. Add `l1.package.<slug>` slots as `missing`. If none of those dirs exist, one root row.
3. **Entry points** (`l1.entrypoints`). From package.json `bin`, `main`, `cmd/`, `src/index.*`, known server files. Unknown is fine.
4. **In-scope package stubs** (`l1.package.<slug>`). Only after `l1.scope` is not `missing`. Write the package-card shape from the contract via the `map-context` rules. Deferred slugs: no card, status `deferred`.
5. **Picked flows** (`l1.flow.<slug>`). Only after `l1.flows.pick`. Write `maps/flows/<slug>.md` (one path, ≤15 citations).
6. **Review** (`review`). After every write batch.

If more than eight packages, split cartography by top-level group. Discard worker sentences with no path.

Conflict (CI vs README): do not ask who wins. Record CI as proposed, add landmine + unknown. Only ask if they must settle “CI is stale.”

## Human-gated order (one question)

Use the contract `kind` values. Keep the question short. List options the tree already discovered. Always mention they can say **defer the rest**.

| First missing slot | `kind` | Ask |
| --- | --- | --- |
| `l1.scope` | `scope` | Packages you found. In scope this pass: all / pick names / defer the rest? |
| `l1.flows.pick` | `flow_pick` | Entry points you found. Trace which 0–3 flows now, or defer? |
| `l1.invariants` | `invariants` | Any must-not-break rules to attest? Or none? |
| `l1.landmines` | `landmines` | Frozen packages or “don’t touch” areas? Or none? |

Do not ask for folder lists, languages, test commands, or a product one-liner (leave identity unknown if README has none).

After invariants/landmines answers: write those L1 files (`- (none attested)` if they said none) and mark slots `attested`.

## Done

Campaign **complete**:

1. Root
2. Files written
3. Each required slot and its status
4. Commands: `(unknown)` or verified argv
5. Review passed
6. Tell them to commit; later `/load-context` / `/map-context` for more depth

Campaign **blocked on human**:

1. What you wrote this turn
2. Slot statuses (missing vs done)
3. The single question (and “defer the rest”)

Stop. Do not start product work in the same turn.
