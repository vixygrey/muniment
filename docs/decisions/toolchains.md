---
status: accepted
area: dependencies
scope: estate
---

# Toolchains and pins

Every repository pins its toolchains and packages exactly, and Dependabot keeps every pin current, rather than leaving them unpinned or updated by hand. A build reproduces, and a new release never fails CI on a day nothing changed. The cost is a weekly stream of update pull requests.

## Decision

- Rust repositories pin a full release in `rust-toolchain.toml`; `Cargo.toml`'s `rust-version` is the oldest Rust supported, and moves only when the code needs a newer one.
- Node repositories use pnpm, take Node and pnpm from `mise.toml` by major version, commit `pnpm-lock.yaml`, and list packages at exact versions.
- `.github/dependabot.yml` updates every ecosystem a repository uses, weekly, with the 7-day cooldown and a `build(deps)` or `ci(deps)` prefix.
- Dependabot's update pull requests are the one exception to "issue before code".

## Options considered

- **Exact pins kept by Dependabot (chosen):** reproducible and current.
- **No pin:** nothing to maintain, but new lints reach CI on Rust's schedule.
- **Exact versions in `mise.toml`:** reproducible, but Dependabot can't update them.

## Consequences

- Dependabot can't read `mise.toml`, so new Node and pnpm major versions are manual changes, and two machines can run different patch releases.
- Dependabot works only on GitHub; elsewhere, pins move by hand.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0006](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0006-rust-toolchain-pin.md), with Rust pins and Dependabot ([quickening#3](https://github.com/vixygrey/quickening/issues/3)).
- 2026-12-13: the Node toolchain (Quickening [ADR-0010](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0010-typescript-toolchain.md), [quickening#11](https://github.com/vixygrey/quickening/issues/11)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/toolchains.md).
