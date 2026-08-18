# ADR: Campaign completeness is finite slots, not total knowledge

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user (proceeded with the campaign approach)
- **Related:** [ADR 0006](0006-skills-first.md), [contract](../../.agents/skills/build-context/references/contract.md)

## Context

The team wants an agent that keeps prompting until layered context is “properly created.” Unbounded “until we know everything” never finishes and produces invented filler.

## Drivers

- Layers must actually land on disk (not only L0).
- Humans must answer scope and tribal facts.
- Unknown and out-of-scope must be first-class so a big repo can finish a pass.

## Options

### A. Finite campaign: stop when no slot is `missing`

- Pros: resumable; honest; matches layers; one question at a time.
- Cons: first pass will not deep-map deferred packages.

### B. Prompt until the human is satisfied with no checklist

- Pros: flexible.
- Cons: no definition of done; essays; restart next session.

### C. Agent-only, never ask

- Pros: fast.
- Cons: invents tribal facts; no scope; wrong for a team repo.

## Decision

Option A. `/build-context` owns `.context/campaign.json`. Complete = every required slot is `verified`, `attested`, `unknown`, or `deferred`.

## Consequences

- Follow through: contract slot table; orchestrator stops on one human question; “defer the rest” is valid.
- We accept: deferred areas have no deep L1 until a later `/map-context` or a new campaign pass.
- Revisit if: teams never leave `in_progress` because the question list is too long — then shrink required slots, do not invent answers.
