# ADR: Compiled maps live in `.context/`

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user (proceeded with recommended bet)
- **Related:** [architecture](../architecture/context-builder.md)

## Context

L1 maps, the IR, the campaign file, the index, and unknowns need a home that is obvious to agents, unlikely to collide with human `docs/`, and stable to point at from `AGENTS.md`.

## Drivers

- Agent-obvious path.
- Keep `docs/` for human product docs of the *target* (or of this repo).
- One directory to grant in sandboxes and to secret-scan.

## Options

### A. `.context/` at the target repo root

- Pros: obvious; not mixed with human architecture docs; easy to gitignore parts later if needed.
- Cons: dot-directory can be hidden in some UIs; some teams dislike dot dirs in git.

### B. `docs/context/`

- Pros: visible next to human docs.
- Cons: mixed audience; many repos already use `docs/` heavily; agents may treat it as human onboarding.

### C. Only root `AGENTS.md` (no extra directory)

- Pros: fewer files.
- Cons: no place for IR, index, or L1 without bloating L0.

## Decision

Option A. IR, campaign, index, unknowns, and maps live under `.context/` at the target root. `AGENTS.md` stays at the root because that is where loaders look.

## Consequences

- Follow through: document the directory in L0; commit `.context/` with the target repo so the next session can resume.
- We accept: a leading-dot path.
- Revisit if: a major tool refuses to read dot-directories.
