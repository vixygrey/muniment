---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Cold read

New and changed requirements, threat models, and decision records are read cold by an agent that is given only the text and its format references and lists the assumptions it had to make, rather than checked by their author alone.
Ambiguity surfaces before code is written.
The cost is an agent run per draft, outside CI.

## Decision

- Muniment keeps one shared prompt, `skills/cold-read/SKILL.md`, usable as a Claude Code skill or a plain prompt; every repository runs its cold reads from it and keeps no copy.
- The reader is given no repository or code, and told to use no tools.
- It runs on the draft in the issue, before [approval](approval.md); a draft changed afterwards, other than to answer it, is read again.
- Each assumption is fixed in the text or answered in the issue as deliberate, with a reason.
- The pull request's `## Requirements affected` section names the cold read, even when no requirement changed.
- `tend` does not run it: it needs a model, and its results vary.

## Options considered

- **A cold read by an agent, before approval (chosen):** a reader without the author's context finds what an implementer would guess.
- **The author's review alone:** the author reads in what they meant.
- **A cold read in CI:** needs a model in CI, and its results vary between runs.

## Consequences

- Approval comes after the cold read is posted in the issue and each assumption it lists is answered.
- The prompt changes in Muniment, by pull request, for every repository at once.

## History

- 2026-12-21: first recorded (#24).
