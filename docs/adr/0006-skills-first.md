# ADR: Skills are the create and use interface

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user
- **Related:** [ADR 0001](0001-files-in-target-repo.md), [skill pack](../../.agents/skills/README.md)

## Context

The team is already inside an AI coding tool, in a large existing repo. Creation must be a repeatable procedure, not a free-form “understand the repo.” Artifacts must remain files any tool can load.

## Drivers

- Operators work in Cursor / Claude / Grok / Codex, in-repo.
- Honesty rules must live in a skill contract, not in ad-hoc prompts.
- ADR 0001: files stay in the target repo.

## Options

### A. Skill pack writes and reviews the contract files

- Pros: matches how the team works; same honesty contract; still portable files.
- Cons: quality depends on the host agent following the skill.

### B. A standalone program as the only way to create files

- Pros: deterministic.
- Cons: rejected — the team will not leave the coding tool to create context.

### C. Skill that only prompts an essay into AGENTS.md

- Pros: fastest to write.
- Cons: the original failure mode.

## Decision

Option A. The interface is `.agents/skills/` (`build-context`, `review-context`, `map-context`, `load-context`). Contract: `build-context/references/contract.md`.

## Consequences

- Follow through: copy or point the pack into each app repo; `/build-context` is the create path.
- We accept: creates are agent-run; there is no separate check binary.
- Revisit if: CI needs a no-agent verifier.
