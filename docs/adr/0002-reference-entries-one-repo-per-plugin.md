# ADR-0002: One canonical repo per plugin; the marketplace lists reference entries only

- **Status:** accepted
- **Date:** 2026-08-13 (records a decision taken across releases 0.3.0–0.6.0)

## Context

The marketplace began by vendoring plugin content: Newton's skill files lived under `plugins/newton/`
in this repository. That arrangement broke down as soon as Newton needed its own home
([`PBNZ/newton-skill`](https://github.com/PBNZ/newton-skill), now
<https://newton.mystuffonline.org/>). Two copies of a skill drift, and the copy in the marketplace
is the one nobody remembers to update — 0.3.0 removed Newton outright, which silently froze every
installation made from this marketplace at `0.2.0` and broke the
`/plugin install newton@pbnz-skills` path that install docs and chat history still pointed at.

The competing pressures: each plugin wants exactly one maintained home, while the marketplace name
`pbnz-skills` is baked into published install instructions and has to keep resolving.

## Decision

Every plugin lives in its own canonical repository and is listed here as a **reference entry** — a
marketplace entry with an object `source` (`git-subdir` plus the repo `url` and the plugin's `path`
inside it), never a vendored copy. This repository holds the listing and the governance around it,
and nothing else.

It follows that:

- There is no `plugins/` tree here, and adding one would be a reversal of this decision, not an
  increment.
- A change to a listed plugin's content is a change in that plugin's repository. A change here is a
  change to the *listing*: a new entry, a description, a category.
- The marketplace version in `.claude-plugin/marketplace.json` tracks the listing, not the plugins.
  A plugin's own release bumps this repo only when the listing text needs to follow it — which is
  what 0.6.1 and 0.6.2 were.

## Consequences

- `/plugin install <name>@pbnz-skills` resolves to the plugin's current canonical version, so the
  old install path stays alive without a second copy to maintain.
- Installations predating a plugin's move stay frozen until the user updates or reinstalls; the
  README banner says so for Newton.
- The release workflow's `SKILL.md` asset collection finds nothing, because there are no
  `SKILL.md` files here. It handles the empty case and creates the release regardless — this is
  expected, not a bug.
- `CONTRIBUTING.md` has to document both paths — the in-repo plugin layout and the reference-entry
  layout — because a contributor cannot tell from the tree which one applies.
- Per-plugin CI, issues, and releases live with each plugin, which is the point; the cost is that
  there is no single place to see the health of all of them.
