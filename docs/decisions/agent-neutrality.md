---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Agent neutrality

The estate's records, skills, templates, and READMEs say what each step needs before any agent's commands, then give each agent's commands side by side, rather than assuming one agent.
Each agent meets the same stated requirements.
The cost is a recipe per agent in use, each kept working.

## Decision

- A step, anything that tells the reader to act, first states its inputs, its output, and, if any, what must not load or run, without commands, flags, or agent names.
- Commands follow: one recipe per agent this record lists, today Claude Code and OMP, each run once when written, and a by-hand fallback.
- A skill is a `SKILL.md` with `name`, matching its folder, and `description` frontmatter: the Agent Skills format several agents read.
- Each repository's root AGENTS.md holds every instruction; a file for one agent, such as `CLAUDE.md`, holds only its import of it.
- An agent coming into use is added here, with a recipe in each step that has commands, in the same pull request.

## Options considered

- **Requirements first, a recipe per agent (chosen):** any agent can follow, and each command has been run.
- **One agent's commands:** other agents skip the step or improvise it.
- **Requirements alone:** each run works out its own commands, differently.

## Consequences

- An agent's update can break its recipe; only the cold-read recipe shows this itself, in the reader's first section.
- No record but this one names an agent outside a recipe.

## History

- 2026-12-21: first recorded (#51).
