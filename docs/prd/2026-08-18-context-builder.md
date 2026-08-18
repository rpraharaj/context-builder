# PRD: Context builder

Keep every heading. Write `n/a` when a section does not apply. Do not invent users, metrics, or legal rules.

- **Status:** accepted
- **Date:** 2026-08-18
- **Author:** this session
- **Reviewers:** none
- **Related:** [approach](../approach.md), [architecture](../architecture/context-builder.md), [skill pack](../../.agents/skills/README.md), [ADR 0006](../adr/0006-skills-first.md), [ADR 0007](../adr/0007-campaign-completeness.md)

## Summary

Developers and teams using coding agents on existing repositories get fluent, unstructured, often wrong context. Context builder is a skill pack the agent runs *inside* the repo already open in their coding tool. It compiles a verified IR and projects layered files (`AGENTS.md` plus `.context/`) that any AI coding tool can load. Success is that every always-on command is either `(unknown)` or evidenced, L1 skeleton files exist for the pass, the campaign has no `missing` slots (unknown/deferred allowed), and `/review-context` demotes anything that started lying.

## Problem

The people hurt are developers and small teams who point Cursor, Claude Code, Codex, Copilot, or Grok at a brownfield repo and get invented architecture, copied-but-wrong commands, and instruction files that rot.

Evidence from the current workflow, not a vendor study we own:

- Agents write long `ARCHITECTURE.md` / `AGENTS.md` files that invent packages, glossaries, and test commands.
- README and comments already lie; agents copy the lie.
- Teams maintain several tool-specific instruction files that drift apart.
- After a few months the files still sound confident and the agent follows the old rule.

The product problem is **untrustworthy context**, not missing documentation.

## Current behavior

The skill pack exists in this repo. Teams copy it into an app (or point the tool at it) and run `/build-context`. Without the pack, the workaround is still: ask an agent to “explore the repo” and accept whatever essay it writes.

## Audience

- Primary: a developer or small team already using an AI coding tool inside an existing application repo.
- Secondary: the same person reviewing the generated file diff and answering a short interview.
- Out of audience: enterprises needing a hosted knowledge graph, compliance archive, or multi-tenant SaaS in v1. Also out: people who only want human onboarding docs (that remains README).

## Goals

- Produce correct, structured, layered context for an existing repo.
- Make unknown explicit instead of filling slots with plausible lies.
- Give any common coding agent a file it already knows how to load (`AGENTS.md`) plus an index for the rest.
- Make rot visible via `/review-context`.
- Keep the always-on card small enough to fit an agent’s instruction budget.

## Non-goals

- Hosted multi-tenant service, billing, or accounts.
- Replacing README or human architecture docs.
- A vector database or “chat with your repo” as the product.
- Auto-inferred business rules written as law.
- A standalone program as the create path.
- Supporting every language ecosystem on day one (unrecognized stacks stay unknown).

## Scope

- In: skill pack run from inside a target repo; discover from the tree/CI; write IR + L0 + campaign + L1 skeleton; human-gated scope/flows/invariants/landmines; review that demotes unevidenced claims; dogfood on our own brownfield repos.
- Out: hosted backend; GUI; team RBAC; automatic tribal-knowledge inference; rewriting the target repo’s application code; spending money or changing cloud accounts.

## Success

- Baseline today: n/a as a numeric KPI. The skill pack exists; honesty still depends on the host agent following the contract.
- Target: n/a as a numeric KPI. Success is the checks.
- Checks (at least one fails on a sloppy one-shot essay):
  - [ ] On a repo whose README says `npm test` and whose CI says something else, L0 does not record `npm test` as the test command.
  - [ ] Every L0 command field is either `(unknown)` or has evidence in the IR.
  - [ ] `/review-context` demotes an L0 command that the IR did not verify.
  - [ ] L0 managed block stays under the contract budget (8 KiB).
  - [ ] Generated files contain no `.env` values, private keys, or other secret-file contents.
  - [ ] A planted invented glossary term that does not appear in the target tree is not written to L0.
  - [ ] After `/build-context` plus answers or “defer the rest”, `campaign.json` has no slot with status `missing`.
  - [ ] `maps/packages.md` exists (or the campaign slot is `unknown` because no package dirs exist).

## User stories

1. As a developer already in a coding tool inside a brownfield repo, I can run `/build-context` so the agent writes layered files and asks me one question at a time until the pass is complete.
2. As a developer, I can see `(unknown)` for commands that were not verified, so I do not trust a guessed `npm test`.
3. As a maintainer, I can run `/review-context` so invented claims are demoted before I commit.
4. As a developer using Cursor or Claude or Grok, I can open `.context/INDEX.md` and know which map to read next.
5. As a reviewer, I can read a diff of managed blocks and see claims change with evidence, not a rewritten novel.

## Journeys

- Happy path: Developer runs `/build-context`. The skill writes L0 + packages map, reviews, then asks scope. After answers (or “defer the rest”) it writes remaining L1 files, reviews, and marks the campaign complete. Developer commits. Later `/load-context` opens the matching maps.
- Empty / first-time: Target is docs-only. Files still write. Commands and glossary are `(unknown)` / empty. Not a failure, and not invented content.
- Error / denied: Skill cannot find a repo root: it stops and says so. Unsafe command candidates stay unknown. Secrets are not copied. Review fail conditions stay open until fixed.
- Permission / role variants: n/a — whoever can write the target tree. No accounts.

## Requirements

### Must

- Run from inside the target repo via the skill pack.
- Discover stack signals from files that exist. Never invent a command that was not a candidate from those files.
- Treat `(unknown)` as a valid, projectable value.
- Attach evidence to every non-unknown operating claim written to L0.
- Prefer CI as the command source of truth when README and CI disagree.
- Project L0 into `AGENTS.md` using managed markers so human text outside markers is preserved.
- Write `.context/manifest.json` (IR), `.context/campaign.json`, `.context/INDEX.md`, `.context/UNKNOWN.md`, and the L1 skeleton (`maps/packages.md` at minimum).
- Review must fail (and fix) missing evidence, excerpt mismatch, budget overrun, or secret-file content.
- Refuse to read or copy secret-class files into the IR or projections.
- Skip well-known generated/vendored directories while walking the tree.

### Should

- Record `proposed_argv` in the IR when a candidate exists but was not executed.
- Extract a small glossary only from terms that appear in the tree.
- Ask at most eight human questions in the first pass (one per turn); “defer the rest” is a valid complete state.
- Work as a copy-or-path install on this repo and other local brownfield repos.

### Later

- Thin `CLAUDE.md` / Cursor / Copilot wrappers and divergence detection.
- Nested per-package `AGENTS.md` for large monorepos.
- MCP `assemble_pack`.

## UX notes

Skills inside the coding tool, not a GUI of our own.

- The agent’s report must name files written, what is unknown, and whether review passed.
- First-time on an empty repo: success + unknowns, not an error.
- n/a for a11y/i18n of a web UI.

## Analytics

n/a — no product analytics. Do not send telemetry.

## Privacy and data

The agent reads the target working tree. It must not upload the tree as a product feature. It must not copy secret-class files into `.context/` or `AGENTS.md`. IR stores file paths, short excerpts, and optional command argv/exit codes — not `.env` contents. Retention is whatever the operator commits to git.

## Constraints

- Technical: local-first; no required network service; output must be files common coding agents already load; L0 must stay small.
- Legal / privacy: do not ingest secrets; do not transmit customer repos.
- Timeline: none set.
- Budget / staffing: this session / the repo owner. No paid cloud services.

## Dependencies

The host coding tool must load `.agents/skills/` (or a copy under `.grok/`, `.claude/`, `.cursor/`). Design-partner repos are local working copies owned by the same operator.

## Rollout

- Flag / experiment: n/a
- Markets / segments: dogfood on the owner’s repos first.
- Support / comms: n/a
- Rollback of the product change: delete generated files or revert the commit that added them; the target application is unchanged.

## Risks

- Operators treat L0 as complete understanding and stop looking at code.
- The host agent ignores the contract and invents anyway (mitigate: `/review-context` + human diff).
- Generated files are committed with secrets from a misclassified file.
- Scope creeps into a platform before review is habit.

## Assumptions

- The operator is already in a coding tool that can load this skill pack.
- Target repos are ordinary application/library trees (git optional but preferred).
- Coding agents in use will load `AGENTS.md` or can be pointed at it.

## Open questions

- Blocking: none
- Non-blocking:
  - Which two brownfield repos besides this one are the first dogfood targets.

## Next

Dogfood `/build-context` on a real app repo until the campaign completes (or they defer). Then `/load-context` on a real change.
