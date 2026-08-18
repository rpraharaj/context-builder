---
name: review-context
description: Audit AGENTS.md, .context/, and campaign.json for invented claims, missing evidence, secrets, L0 size, and false campaign completion. Use when the user runs /review-context, after /build-context, or asks whether generated repo context is honest.
argument-hint: "[path]"
user-invocable: true
---

# Review context

Read `../build-context/references/contract.md`. If missing, stop.

## Scope

Target = user path or git root or workspace.

Read `.context/manifest.json`, `.context/campaign.json` if present, `AGENTS.md`, `.context/INDEX.md`, `.context/UNKNOWN.md`, and `.context/maps/**`. If the IR is missing, fail and tell them to run `build-context`.

Do not add new claims. Do not implement product features. You may only delete, demote to `(unknown)`, move a sentence into `UNKNOWN.md`, or set a campaign slot back from `complete`/`verified` when the files no longer support it.

## Apply every fail condition in the contract

Walk them in order. Fix files, then re-read. `proposed_argv` may stay in the IR while L0 says `(unknown)`.

If `campaign.status` is `complete` but a slot is `missing`, set `status` to `in_progress` and restore `next_prompt` for that slot.

## Done

Report pass or the fixes. If a fail remains (secret you cannot safely rewrite), say so. Stop.
