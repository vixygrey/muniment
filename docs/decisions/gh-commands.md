---
status: accepted
area: process
scope: estate
---

# gh commands

Agents run a short, named list of gh commands without asking, and every other gh command needs approval each time, rather than approval for everything or only for changes. Approvals that are always given stop being asked for. The cost is that agents can create and comment on issues and open pull requests unasked.

## Decision

- These run without asking: every `gh issue` command except `gh issue delete` and `gh issue transfer`; `gh pr create`, `checkout`, `status`, `checks`, `view`, and `list`; and `gh run list`, `watch`, and `view`.
- Every other `gh` command needs the user's approval, each time, before it runs, such as `gh pr merge`, `gh pr edit`, `gh pr comment`, `gh repo`, `gh release`, and `gh api`.
- The list names commands, not kinds of command, so no judgment is needed; changing it changes this record.
- Every repository's AGENTS.md carries the list.

## Options considered

- **A named list (chosen):** no judgment calls.
- **Approval for every command:** every read waits for an approval that is always given.
- **Approval only for commands that change something:** needs a judgment for each command.

## Consequences

- Issue comments, new and closed issues, and opened pull requests are public, so a mistake shows until someone corrects it.
- Merging, editing a pull request, deleting or moving an issue, and `gh api` still stop for the user.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0008](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0008-jj-by-default.md), with every `gh` command needing approval ([quickening#25](https://github.com/vixygrey/quickening/issues/25)).
- 2026-12-14: the named list (Quickening [ADR-0017](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0017-gh-commands-without-asking.md), [quickening#65](https://github.com/vixygrey/quickening/issues/65)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/gh-commands.md).
