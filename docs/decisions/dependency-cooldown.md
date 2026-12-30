---
status: accepted
area: process
scope: estate
long: the rule names each tool's mechanism, and the exemption for the estate's own releases in each
---

# Dependency cooldown

Every repository refuses a package version from outside the estate younger than 7 days, through Dependabot's cooldown, pnpm's own setting, and review, rather than a script comparing publish dates. Such a release has a week to be found broken or malicious before it arrives. The cost is that a fix published within the week needs a deliberate exception.

## Decision

- Every `updates` entry in `.github/dependabot.yml` sets `cooldown.default-days: 7`.
- A version set by hand is at least 7 days old, unless it is an estate release.
- The maintainer merges a `rust-toolchain` pull request only once its Rust release is 7 days old.
- Node projects set `minimumReleaseAge: 10080` in `pnpm-workspace.yaml`, so pnpm refuses younger versions and writes no exception.
- An estate release, a package published from a repository the estate's records govern, skips the wait: each `updates` entry whose ecosystem holds estate packages lists their names under `cooldown.exclude`, and pnpm projects list them under `minimumReleaseAgeExclude`.

## Options considered

- **pnpm's minimum release age (chosen):** enforced at every install.
- **A CI script comparing publish dates:** covers any ecosystem, but is new code, and installs still take young versions.
- **pnpm's default:** a young version installs with a committed exception that turns the guard off.

## Consequences

- Dependabot's security updates skip the cooldown, so pnpm refuses such a fix until the week passes, unless the minimum is lowered for that install.
- New projects start on versions up to a week behind the newest.
- Outside pnpm, only Dependabot and review enforce the wait.
- Dependabot opened Rust 1.101.0's pull requests the day after its release, though GitHub documents cooldown for `rust-toolchain`.
- A fault in an estate release can reach the repositories that adopt it as soon as it's published.

## History

- 2026-12-14: first recorded, from Quickening's [ADR-0019](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0019-minimum-release-age.md) ([quickening#69](https://github.com/vixygrey/quickening/issues/69)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/dependency-cooldown.md).
- 2026-12-28: `rust-toolchain` pull requests wait for review, because Dependabot opens them early (#64); [the old text](https://github.com/vixygrey/muniment/blob/3c71b869161969929045ab6e6d360d0b8f3a2f0c/docs/decisions/dependency-cooldown.md).
- 2026-12-30: `tend` refuses a Rust release younger than 7 days, because review alone lets one through (#78); [the old text](https://github.com/vixygrey/muniment/blob/dd984024f713975a28ea2f0cf6e8a9a619607230/docs/decisions/dependency-cooldown.md).
- 2026-12-30: the toolchain's wait returns to review, because a `tend` check costs more than the toolchain's cooldown protects (#80); [the old text](https://github.com/vixygrey/muniment/blob/ec0f9e24f635c5059c411c96033ea33f72de6729/docs/decisions/dependency-cooldown.md).
- 2026-12-30: the estate's own releases skip the wait, because nobody outside the estate would find a fault in them first (#82); [the old text](https://github.com/vixygrey/muniment/blob/873903870d5111024bab367a5e1c1f1ed9f1e191/docs/decisions/dependency-cooldown.md).
