---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Authorship and review

An [audited](audited-profile.md) repository states in an AI declaration that the maintainer reviews and merges every change, and in each pull request's AI assistance section how AI tools helped, rather than leaving authorship implicit.
Who wrote each change and who approved it is on record.
The cost: the maintainer's own changes have no second reviewer, a limitation the declaration states.

## Decision

- `AI-DECLARATION.md`, at the root, has the shape of [Briarcrypt's](https://github.com/vixygrey/briarcrypt/blob/295e7a93e22b476ccb94ae61ee529d23dfaaf1e0/AI-DECLARATION.md): tools in use, what AI has produced, human accountability, and limits.
- A pull request that first uses an AI tool adds it to the declaration.
- The pull request template has `## AI assistance` directly after `## Verification`: which AI tools wrote or changed content and how, and what the maintainer checked, or, when none did, only "None.".
- A commit an agent wrote carries a `Co-Authored-By:` trailer naming the agent.
- The maintainer's merge is the approval, and GitHub records it.
- The declaration states that the maintainer's own changes, with or without AI help, have no second reviewer.
- The audited profile requires all of the above; other repositories may adopt it, following the same rules.

## Options considered

- **A declaration and a section per pull request (chosen):** authorship and approval on record, limits stated.
- **Implicit authorship:** silence, where people evaluating the software now ask directly.
- **A second human reviewer:** none exists on a solo estate.

## Consequences

- Commit history, trailers, and merge records together answer who wrote and who approved each change.

## History

- 2026-12-21: first recorded (#31).
