<!-- Once the masthead is painted (see .assets/BRAND.md), replace this comment with it:
![Muniment: the motif, described for someone who can't see it](.assets/muniment-masthead.png) -->

# 📜 Muniment

<!-- The hook, a short gothic line, goes here once it is decided (see .assets/BRAND.md). -->

Muniment keeps the rules every repository on the estate shares: the estate-wide decision records, and the theme rules and master brand guide.

> **Status: in use.**
> The estate-wide decision records are in [docs/decisions/](docs/decisions/), and the estate's master brand guide and theme rules in [.assets/BRAND.md](.assets/BRAND.md).

## Documents

- [AGENTS.md](AGENTS.md): how work is done in this repository, for agents and people.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to contribute, in short.
- [docs/decisions/](docs/decisions/): the design decisions, each with its context and costs.
- [.assets/BRAND.md](.assets/BRAND.md): the master brand guide for the estate, the shared theme across [vixygrey](https://github.com/vixygrey)'s repositories, with its theme rules and Muniment's own room.

## Cold read

The shared [cold-read](docs/decisions/cold-read.md) prompt is [`skills/cold-read/SKILL.md`](skills/cold-read/SKILL.md).
To use it as a Claude Code skill, link that folder into `~/.claude/skills/`, for example `ln -s "$PWD/skills/cold-read" ~/.claude/skills/cold-read` from a Muniment checkout, then ask for a cold read of an issue's draft.
Without Claude Code, follow its steps by hand.

## License

[MIT](LICENSE).
