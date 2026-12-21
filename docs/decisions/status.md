---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Status

A repository states its status as one level from a fixed list in both its README and AGENTS.md, with the details only in the README, rather than free wording in several places.
The two cannot drift apart unnoticed, because `tend` checks they match.
The cost is a coarse level that needs the README for detail.

## Decision

- The levels, in order: pre-implementation, early development, working, released, deployed, in use (for repositories that are not software), and pressed.
- The README has one status line, `> **Status: <level>.**`, followed by what works and what does not.
- AGENTS.md has `**Current status: <level>.**` and a link to the README for the details.
- Status names issues or milestones, never task IDs.
- Themed wording may follow in prose, never in the level.

## Options considered

- **One level from a fixed list, details in the README (chosen):** one story, checked.
- **Free wording in each file:** richer, but the files drift apart.
- **Status only in the README:** agents reading AGENTS.md first miss it.

## Consequences

- `tend` checks that both files state the same level from the list, and that neither cites a task ID.
- A level changes in one pull request touching both files.

## History

- 2026-12-21: first recorded (#23).
