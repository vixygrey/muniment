---
status: accepted
area: process
scope: estate
---

# Dependency cooldown

Every repository refuses a package version younger than 7 days, through Dependabot's cooldown, pnpm's own setting, and Hedgewitch's `tend` for the Rust toolchain, rather than review alone. A release has a week to be found broken or malicious before it arrives. The cost is that a fix published within the week needs a deliberate exception.

## Decision

- Every Dependabot configuration has a 7-day cooldown.
- A version set by hand is at least 7 days old, or its commit carries the git trailer `Cooldown-exception: <reason>`.
- `tend` fails when `rust-toolchain.toml` pins a stable release whose channel manifest is dated fewer than 7 days before the UTC day it runs, or whose date it can't read, unless the pin's latest commit carries that trailer.
- Node projects set `minimumReleaseAge: 10080` in `pnpm-workspace.yaml`, so pnpm refuses younger versions and writes no exception.

## Options considered

- **A check in `tend` (chosen):** every Rust repository already runs it in CI.
- **Review alone:** no new code, but nothing stops a merge the reviewer misses.
- **A script in each repository:** no Hedgewitch change, but copies drift.

## Consequences

- Dependabot's security updates skip the cooldown, so pnpm refuses such a fix until the week passes, unless the minimum is lowered for that install.
- New projects start on versions up to a week behind the newest.
- Outside pnpm and the toolchain, only review checks a version set by hand.
- Dependabot has opened `rust-toolchain` pull requests the day after a release (#64); their required `tend` check fails until rerun after the week.

## History

- 2026-12-14: first recorded, from Quickening's [ADR-0019](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0019-minimum-release-age.md) ([quickening#69](https://github.com/vixygrey/quickening/issues/69)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/dependency-cooldown.md).
- 2026-12-28: `rust-toolchain` pull requests wait for review, because Dependabot opens them early (#64); [the old text](https://github.com/vixygrey/muniment/blob/3c71b869161969929045ab6e6d360d0b8f3a2f0c/docs/decisions/dependency-cooldown.md).
- 2026-12-30: `tend` refuses a Rust release younger than 7 days, because review alone lets one through (#78); [the old text](https://github.com/vixygrey/muniment/blob/dd984024f713975a28ea2f0cf6e8a9a619607230/docs/decisions/dependency-cooldown.md).
