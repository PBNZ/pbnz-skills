# ADR-0001: Adopt the RepoKit standard as `collection` × Core + Public + Published

- **Status:** accepted
- **Date:** 2026-08-13

## Context

This repository predates the RepoKit standard. It was created in April 2026 and already carried
most of the Public-tier furniture — `LICENSE`, `SECURITY.md`, `CODE_OF_CONDUCT.md`,
`CONTRIBUTING.md`, issue and PR templates, and a validation workflow — but none of the Core
orientation layer: no canonical agent file, no START-HERE map, no ADR log, and no resume-state
artifact. A fresh session had to reconstruct the repo's shape from the README and the workflows.

Two facts constrain the profile:

- The repository is **public** and it **ships**: `/plugin marketplace add PBNZ/pbnz-skills` is a
  published install path, referenced in install docs and chat history going back to 0.1.0. The
  registry *is* the git repo.
- The repository is **not** a plugin and holds no plugin source. Every listed plugin resolves to a
  `git-subdir` source in another repository (see [ADR-0002](0002-reference-entries-one-repo-per-plugin.md)).

RepoKit types considered: `skill-plugin` describes a plugin, which this is not; `collection`
describes a multi-component repo with a top-level map, which is exactly what a marketplace
manifest plus the README table are — even though the components live elsewhere.

## Decision

Adopt the standard at **type `collection`, tier Core + Public + Published**, with the
**marketplace-only publish profile** (bump the manifest and changelog, tag, push — no
`release-please`, because it cannot cleanly annotate a JSON manifest and there is no registry
upload step to gate).

Concretely, this adds the Core layer that was missing:

- `AGENTS.md` as the canonical agent file, with the START-HERE map and an adoption marker; a thin
  `CLAUDE.md` that imports it.
- `docs/adr/` (this log) and `docs/CHECKPOINT.md` as the resume-state artifact.
- `scripts/repokit-check.ps1`, wired into the Validate workflow, and
  `scripts/install-privacy-guard.ps1` for local pre-commit protection.

Three variances are declared in the START-HERE map rather than silently absorbed: no test suite
(the validation scripts are the correctness gate), the marketplace-only publish profile, and the
absent `collection` type overlay.

Existing decisions are kept as they are — Apache-2.0, author identity as the GitHub handle
`PBNZ` with a noreply address, and no email addresses anywhere in the tree — because they already
match the standard's defaults.

## Consequences

- A fresh session reads one map instead of inferring layout, and `pwsh scripts/repokit-check.ps1`
  turns "is this repo still shaped the way it says it is" into a CI answer rather than a review
  question.
- History before `0f50228` is out of scope for compliance, per the adoption marker in `AGENTS.md`.
  An audit that flags pre-adoption commits is reading the marker wrong.
- `scripts/check_no_private_contact.py` now allows the literal `noreply@github.com`: the RepoKit
  scripts match against GitHub's web-flow commit identity by design, and it is a platform address,
  not a personal contact.
- The repo gains a PowerShell 7 dependency for the two RepoKit scripts, alongside the existing
  Python 3.12 one. Both are preinstalled on GitHub-hosted runners, and neither is needed to *use*
  the marketplace — only to maintain it. The zero-build rule is unaffected.
- Every future release is still hand-cut. If that becomes a burden, revisit release automation;
  the variance row makes the choice visible rather than accidental.
