---
status: accepted
area: process
scope: estate
---

# Landing pull requests

Every repository lands pull requests as GitHub merge commits, so each commit keeps its author's signature and GitHub enforces every rule on main with no bypass. Squash and rebase merges re-sign or replace the commits. The cost is a history on main that isn't linear.

## Decision

- Pull requests land with GitHub's merge commit and its default message, from a branch up to date with `main`; it is the only merge method a repository allows.
- The ruleset on `main` requires pull requests, signed commits, and the `Checks` job where there is one, has no bypass actors, and leaves linear history off.
- A branch stays current by rebasing, and every CI workflow's `Checks` job fails when a pull request contains a merge commit `main` doesn't have.
- Merge commits are the one exception to Conventional Commits.

## Options considered

- **Merge commits (chosen):** signatures kept, no bypass.
- **A landing workflow with a bypass deploy key:** linear, but it must re-verify every rule on `main`.
- **Squash merge:** linear, but signed by GitHub's key, and the atomic commits are lost.

## Consequences

- `git log --first-parent` shows one line per pull request, and `git bisect --first-parent` finds the pull request first.
- `main` gains a merge commit per pull request, signed by GitHub's key.
- A repository with no CI workflow keeps merge commits out of pull requests by AGENTS.md alone.
- `Checks` fetches the whole history, which is slower in a large repository.

## History

- 2026-12-14: first recorded, from Quickening's [ADR-0020](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0020-land-workflow.md), with pull requests landing through Quickening's Land workflow ([quickening#71](https://github.com/vixygrey/quickening/issues/71)).
- 2026-12-17: merge commits replace the Land workflow (Quickening [ADR-0022](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0022-merge-commits.md), [quickening#82](https://github.com/vixygrey/quickening/issues/82)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/landing.md).
