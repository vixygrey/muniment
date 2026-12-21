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
It is an Agent Skills `SKILL.md`, so any agent that reads skills can use it ([agent-neutrality](docs/decisions/agent-neutrality.md)).
From the checkout's root, link that folder into your agent's skills directory, creating the directory first if it's missing, then ask for a cold read of an issue's draft:

| Agent | Command |
| --- | --- |
| Claude Code | `mkdir -p ~/.claude/skills && ln -s "$PWD/skills/cold-read" ~/.claude/skills/cold-read` |
| OMP | `mkdir -p ~/.omp/agent/skills && ln -s "$PWD/skills/cold-read" ~/.omp/agent/skills/cold-read` |
| By hand | Follow the skill's steps yourself. |

Keep `main` checked out, since the skill is read from it; pull to update the skill.

## License

[MIT](LICENSE).
