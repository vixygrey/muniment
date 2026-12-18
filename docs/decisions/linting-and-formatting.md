---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Linting and formatting

In the context of Node projects whose type checks missed unhandled promises and `any`, facing a choice between type-aware linting and TypeScript 7's faster compiler, we chose ESLint with typescript-eslint's strict type-checked rules and Prettier, on TypeScript 6, over linting without types, to enforce the rules AGENTS.md states, accepting TypeScript 6 until typescript-eslint supports 7.

## Decision

- Node projects lint with ESLint, which checks only for mistakes, and format with Prettier, which owns formatting.
- TypeScript, SvelteKit, and Astro projects run typescript-eslint's strict type-checked rules, with eslint-plugin-svelte or eslint-plugin-astro for their files; plain browser JavaScript runs ESLint's recommended rules.
- Prettier leaves out lockfiles, build output, and Markdown.
- Markdown is linted with rumdl, every rule on except line length, since prose is one sentence per line.

## Options considered

- **Type-aware ESLint and Prettier (chosen):** catches unhandled promises.
- **TypeScript 7, linting without types:** loses the unhandled-promise check.
- **ESLint Stylistic for formatting:** doesn't format HTML, CSS, or Svelte and Astro markup.

## Consequences

- An unhandled promise, an `any`, or unformatted code fails the checks.
- Type-checked rules don't reach TypeScript in `.astro` frontmatter.
- Node projects install more packages, and linting lengthens each check run.
- Whether Biome replaces Prettier and ESLint is open ([quickening#87](https://github.com/vixygrey/quickening/issues/87)).

## History

- 2026-12-14: one Markdown lint configuration with line length off (Quickening [ADR-0015](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0015-markdown-lint.md), [quickening#60](https://github.com/vixygrey/quickening/issues/60)); Quickening's own CI check stays there.
- 2026-12-14: ESLint and Prettier in Node projects (Quickening [ADR-0014](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0014-linting-and-formatting.md), [quickening#54](https://github.com/vixygrey/quickening/issues/54)).
