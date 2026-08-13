# AGENTS.md — pbnz-skills

A personal [Agent Skills](https://agentskills.io) marketplace. Every plugin has its own canonical
repository and is listed here as a **reference entry** — this repo holds the listing, never a copy
of the plugin.

Type: `collection` · Tier: Core + Public + Published

This repo follows the **RepoKit** standard. For the conventions and the pre-commit / pre-PR
checklists, use the `repo-standard` skill (RepoKit:
[`PBNZ/repo-kit`](https://github.com/PBNZ/repo-kit) — `/plugin marketplace add PBNZ/repo-kit`).

## START-HERE map — where things live

| What | Where |
|---|---|
| Rules and orientation for agents | this file. [`CLAUDE.md`](CLAUDE.md) is a thin `@AGENTS.md` import |
| Resume state — where this repo was left | [`docs/CHECKPOINT.md`](docs/CHECKPOINT.md) |
| Decisions and rationale | [`docs/adr/`](docs/adr/), template [`docs/adr/0000-template.md`](docs/adr/0000-template.md) |
| User-visible changes | [`CHANGELOG.md`](CHANGELOG.md), Keep a Changelog format |
| The marketplace manifest — the product of this repo | [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) |
| Plugin content (skills, code, plugin manifests) | **not here** — in each plugin's canonical repo, see [ADR-0002](docs/adr/0002-reference-entries-one-repo-per-plugin.md) |
| Hostnames a `SKILL.md` body may link to | [`.github/skill-url-allowlist.txt`](.github/skill-url-allowlist.txt) |
| Validation scripts (Python 3.12) | [`scripts/`](scripts/) — run by the Validate workflow |
| RepoKit compliance self-check | [`scripts/repokit-check.ps1`](scripts/repokit-check.ps1) |
| Local privacy guard installer (run once per clone) | [`scripts/install-privacy-guard.ps1`](scripts/install-privacy-guard.ps1) |
| CI | [`.github/workflows/validate.yml`](.github/workflows/validate.yml) |
| Release automation | [`.github/workflows/release.yml`](.github/workflows/release.yml) — attaches assets on a `v*.*.*` tag |
| Issue and PR templates | [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/), [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) |
| Review guidance for GitHub Copilot | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) |
| Contributor guide | [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| Governance | [`LICENSE`](LICENSE) (Apache-2.0), [`SECURITY.md`](SECURITY.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) |
| **Variance** — tests | No test suite. The repo is configuration and prose; correctness is enforced by the validation scripts in [`scripts/`](scripts/), run on every push and PR |
| **Variance** — publish profile | Marketplace-only: no `release-please`. Publishing is bumping the version in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) + [`CHANGELOG.md`](CHANGELOG.md), tagging `vX.Y.Z`, and pushing. See [ADR-0001](docs/adr/0001-repokit-profile.md) |
| **Variance** — type overlay | The RepoKit `collection` overlay is an upstream stub, and this repo has no per-component subdirs — every component is a reference entry to another repo. See [ADR-0002](docs/adr/0002-reference-entries-one-repo-per-plugin.md) |

RepoKit adopted: 2026-08-13 — history up to and including `0f50228` predates the standard.

## Ground rules

- `AGENTS.md` is the canonical agent file; `CLAUDE.md` is a thin `@AGENTS.md` import (Claude Code
  reads `CLAUDE.md`, not `AGENTS.md`).
- Conventional Commits; one concern per PR. Record notable decisions as ADRs in
  [`docs/adr/`](docs/adr/).
- Ceremony scales by visibility — this repo is at the **Core + Public + Published** tier.
- **Plugin content changes never land here.** A listed plugin's skills, code, and manifest live in
  its canonical repo; this repo changes only when the *listing* changes. Adding a plugin whose
  content genuinely belongs here is a decision that needs an ADR first.
- **No email addresses or personal contact details anywhere in the tree** — GitHub-native channels
  only (private vulnerability reporting, issues, Discussions). This is a hard CI failure via
  `scripts/check_no_private_contact.py`, not a style preference.
- The author is the **GitHub handle** everywhere — commit identity, metadata, copyright lines.
  Don't override it with a real name or personal address (the `repo-standard` skill's
  `standard/the-standard.md`, *Author identity*).
- **Zero build.** No Node.js, no bundler, no compiled dependencies. The only runtime is Python
  3.12 for the validation scripts and PowerShell 7 for the RepoKit scripts.
- Don't rewrite the Markdown body of a `SKILL.md` — body text is prompt content, hand-tuned by its
  maintainer, and in this repo it lives in another repository anyway.
- Link, don't just name: in docs, issues, and your own chat output to the human, anything they
  might open is a clickable markdown link; code formatting is only for paste-material (the
  `repo-standard` skill's `standard/doc-style.md`, *Links*).
