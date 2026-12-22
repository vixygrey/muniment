---
status: accepted
area: process
scope: estate
---

# Line endings

Every repository stores text files with LF line endings through `* text=auto eol=lf` in `.gitattributes`, rather than through each person's `core.autocrlf`. Every machine then commits the same bytes. The cost is that a file that must keep CRLF needs its own line.

## Decision

- Every repository has a `.gitattributes` containing `* text=auto eol=lf`.
- A repository with CRLF already committed renormalizes once, with `git add --renormalize .`, when it adds the file.

## Options considered

- **`.gitattributes` (chosen):** travels with the repository.
- **`core.autocrlf = input` for everyone:** the same effect, but a new machine can miss it.
- **`.editorconfig` alone:** only editors read it, not git.

## Consequences

- git stores LF whatever each person's `core.autocrlf` says.
- A file that must keep CRLF, such as a Windows batch file, needs its own `-text` or `eol=crlf` line.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0009](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0009-lf-line-endings.md), with LF through `.gitattributes` and jj's EOL setting ([quickening#30](https://github.com/vixygrey/quickening/issues/30)).
- 2026-12-16: `.gitattributes` alone (Quickening [ADR-0021](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0021-git-alone.md), [quickening#80](https://github.com/vixygrey/quickening/issues/80)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/line-endings.md).
