# Agent defaults

These rules apply in every session in this repository, in any coding agent.

- Do not claim tests, types, lint, or builds passed unless this session ran the command and captured the output.
- Do not commit secrets, `.env` files, credentials, or private keys.
- Match this repository's tools and style. Do not introduce a new stack or formatter.
- Smallest change that satisfies the request. Prefer reuse, the standard library, and native platform features over new code or new dependencies. No drive-by refactors.
- Do not force-push shared branches. Do not amend other people's commits.
- Do not delete or skip a failing test to get a green run.
- Product interface is the skill pack in `.agents/skills/` ([ADR 0006](docs/adr/0006-skills-first.md)).
- Honesty and campaign slots live in `.agents/skills/build-context/references/contract.md` only.

If the `ready-to-merge` skill is installed, run it before calling a change done. Otherwise apply `engineering-bar`.

## This repo

<!-- managed-by: explore-codebase -->

- **Root:** `/Users/rajeshpraharaj/Documents/Raj/VibeCoding/context-builder`
- **Languages:** Markdown
- **Install:** (unknown)
- **Run:** (unknown)
- **Test:** (unknown)
- **Lint:** (unknown)
- **Typecheck:** (unknown)
- **Build:** (unknown)
- **Layout:** `.agents/skills/` is the product pack; `docs/` holds approach, PRD, architecture, and ADRs.
- **Do not edit:** (none found)

<!-- end-managed-by: explore-codebase -->

## Glossary

<!-- managed-by: explore-codebase-glossary -->

- **IR** — Context intermediate representation; canonical store at `.context/manifest.json` in a target repo.
- **L0** — Always-on operating card projected to `AGENTS.md`.
- **L1** — On-demand maps under `.context/maps/`.
- **Claim** — A statement with evidence, confidence, and last-verified metadata.
- **Projection** — Markdown compiled from the IR.
- **Honest L0** — Evidenced or `(unknown)` commands only.
- **Campaign** — Context create loop; complete when no slot is `missing` ([ADR 0007](docs/adr/0007-campaign-completeness.md)).

<!-- end-managed-by: explore-codebase-glossary -->
