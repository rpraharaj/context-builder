# ADR: Context artifacts live in the target repo

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user
- **Related:** [PRD](../prd/2026-08-18-context-builder.md), [architecture](../architecture/context-builder.md), [ADR 0006](0006-skills-first.md)

## Context

The product must produce context that any AI coding tool can use. Those tools already load files from the working tree (`AGENTS.md`, rules directories). A hosted graph would only help tools we integrate with.

## Drivers

- Portability across Cursor, Claude Code, Codex, Copilot, Grok, and whatever comes next.
- Reviewability: context changes must be git diffs.
- No required network or account.

## Options

### A. Write `AGENTS.md` and `.context/` into the target repo

- Pros: works offline; native to how agents load instructions; diffs are obvious.
- Cons: each repo carries the artifacts; refresh is per-repo.

### B. Hosted service / control plane

- Pros: cross-repo query; easier productization later.
- Cons: lock-in; privacy; fails offline; does not by itself feed `AGENTS.md`.

### C. Do nothing (keep one-shot agent essays)

- Pros: no new tool.
- Cons: this is the problem statement.

## Decision

Option A. The target repo is both the input and the place compiled context lives. How those files are created is the skill pack ([ADR 0006](0006-skills-first.md)).

## Consequences

- Follow through: output paths are part of the public contract.
- We accept: no central knowledge graph; no cross-repo search in v1.
- Revisit if: a large team cannot operate without a shared hosted index *and* file projections still exist.
