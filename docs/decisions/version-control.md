---
status: accepted
area: process
scope: estate
---

# Version control

Every repository uses git alone, rather than jj colocated with git. Each step has one way to do it, and one set of commands to document. The cost is that the secret scan depends on hooks installed in each clone.

## Decision

- git is the only version control tool; no repository's workflow asks for jj or describes it.
- `quickening new` creates a git repository on `main`, and `--no-vcs` skips it.
- AGENTS.md gives the git command for each workflow step, the settings that sign every commit and tag, and the command that installs the hooks once in each clone.

## Options considered

- **git alone (chosen):** one documented way per step.
- **jj as an optional second tool:** every step documented twice, and two paths for the secret scan.
- **jj by default, colocated with git:** jj runs no git hooks and doesn't read `.gitattributes`.

## Consequences

- A clone without its hooks installed commits and pushes unscanned; only GitHub's push protection, where it is on, remains.
- A signing key that asks for a touch or passphrase asks at each commit and each rebase.
- Rewriting a pushed branch takes `git push --force-with-lease`.
- git's reflog covers commits, but not uncommitted changes, which jj's operation log did.
- A repository created with jj keeps its `.jj/` directory until someone deletes it.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0008](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0008-jj-by-default.md), with jj by default, colocated with git ([quickening#25](https://github.com/vixygrey/quickening/issues/25)).
- 2026-12-16: git alone (Quickening [ADR-0021](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0021-git-alone.md), [quickening#80](https://github.com/vixygrey/quickening/issues/80)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/version-control.md).
