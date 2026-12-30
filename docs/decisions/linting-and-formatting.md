---
status: accepted
area: process
scope: estate
---

# Linting and formatting

Node projects lint with ESLint and typescript-eslint's strict type-checked rules and format with Prettier, rather than linting without types, and Markdown is linted with rumdl. Type-aware rules catch unhandled promises and `any`, which type checks miss. The cost is staying on TypeScript 6 until typescript-eslint supports 7.

## Decision

- Node projects lint with ESLint, which checks only for mistakes, and format with Prettier, which owns formatting.
- TypeScript, SvelteKit, and Astro projects run typescript-eslint's strict type-checked rules, with eslint-plugin-svelte or eslint-plugin-astro for their files; plain browser JavaScript runs ESLint's recommended rules.
- Prettier leaves out lockfiles, build output, and Markdown.
- Markdown is linted with rumdl, every rule on except line length, since prose is one sentence per line.

## Options considered

- **Type-aware ESLint and Prettier (chosen):** catches unhandled promises with TypeScript's own types.
- **Biome:** one faster tool, but its Svelte and Astro support is experimental, and its promise check infers types rather than asking TypeScript.
- **TypeScript 7, linting without types:** loses the unhandled-promise check.

## Consequences

- An unhandled promise, an `any`, or unformatted code fails the checks.
- Type-checked rules don't reach TypeScript in `.astro` frontmatter.
- Node projects install more packages, and linting lengthens each check run.
- Biome is considered again once its Svelte and Astro support leaves experimental.

## History

- 2026-12-14: first recorded, from Quickening's [ADR-0015](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0015-markdown-lint.md), with one Markdown lint configuration and line length off, while Quickening's own CI check stays there ([quickening#60](https://github.com/vixygrey/quickening/issues/60)).
- 2026-12-14: ESLint and Prettier in Node projects (Quickening [ADR-0014](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0014-linting-and-formatting.md), [quickening#54](https://github.com/vixygrey/quickening/issues/54)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/linting-and-formatting.md).
- 2026-12-29: Biome is considered and declined, and ESLint Stylistic leaves the options, because Biome's Svelte and Astro support is experimental and its promise check doesn't use TypeScript's types ([quickening#87](https://github.com/vixygrey/quickening/issues/87)); [the old text](https://github.com/vixygrey/muniment/blob/c52d433760bd41fa46b9d5a2bf6bb4d6ec15112f/docs/decisions/linting-and-formatting.md).
