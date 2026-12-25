---
status: accepted
area: ci
scope: estate
---

# Continuous integration

Every repository with checks runs exactly the checks its AGENTS.md lists in a CI workflow, on every pull request and every push to main, rather than relying on someone to run them by hand. Every change, Dependabot's included, is checked the same way. The cost is that a workflow can only be tested on GitHub.

## Decision

- A repository with checks has `.github/workflows/ci.yml`, run on every pull request and every push to `main`, with read-only permissions, running exactly the commands its AGENTS.md lists.
- Its `Checks` job is required on `main`.
- Actions are pinned to full commit SHAs, with the version in a comment, and Dependabot updates them.
- A repository with `docs/decisions/` or `docs/specs/` runs `hedgewitch tend` in `Checks`, after the tests, with the test-listing command's output as `--tests` and the pull request's base as `--base`.
- `tend` comes from a pinned Hedgewitch release: through Hedgewitch's Action by default, or through the repository's own task runner, which pins the same way.

## Options considered

- **CI running AGENTS.md's checks (chosen):** one list, run everywhere.
- **Checks run by hand:** nothing catches what someone forgot.
- **Actions pinned to tags such as `@v7`:** easier to read, but a tag can be moved to other code.

## Consequences

- Dependabot's pull requests are checked like any other.
- A new `tend` rule reaches a repository as a pin update, and warns for one release before it fails.
- A workflow's setup steps show their mistakes only in a real run on GitHub.
- A repository with no checks has no workflow.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0012](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0012-ci-workflows.md), whose check of Quickening's own templates stays there ([quickening#45](https://github.com/vixygrey/quickening/issues/45)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/ci.md).
- 2026-12-21: every repository with decision records or requirement areas runs `hedgewitch tend` in CI (#14); [the old text](https://github.com/vixygrey/muniment/blob/4e6b0029abb59848a1498df783413325b6f55d75/docs/decisions/ci.md).
- 2026-12-25: `tend` runs where `docs/specs/` exists, because [specs](specs.md) moves requirements there (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/ci.md).
