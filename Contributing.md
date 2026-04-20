# Contributing

Thanks for your interest in contributing to Scarf. The canonical contributor guide lives in [`CONTRIBUTING.md`](https://github.com/awizemann/scarf/blob/main/CONTRIBUTING.md) in the repo. This page is a public-facing summary plus a few wiki-specific notes.

## Quick start

1. Fork and clone <https://github.com/awizemann/scarf>.
2. Open `scarf/scarf.xcodeproj` in Xcode 16+.
3. Build and run (requires macOS 14.6+ and Hermes installed at `~/.hermes/`).
4. Read [Build & Run](Build-and-Run) for the codebase tour and [Architecture Overview](Architecture-Overview) for the layering.

## Code conventions

The full list is in [`CONTRIBUTING.md`](https://github.com/awizemann/scarf/blob/main/CONTRIBUTING.md). The non-negotiables:

- **MVVM-F.** Features never import sibling features. Cross-feature concerns go through services or `AppCoordinator`.
- **No commented-out code, no TODOs, no deferred functionality** in PRs.
- **Zero warnings** on build.
- **Read-only DB access.** Never write to `~/.hermes/state.db`.
- **Swift 6 strict concurrency.** `@MainActor` default isolation; `nonisolated` for service methods.
- **Conventional commits.** `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, etc.

## What's good to work on

- Anything in the [Roadmap](Roadmap).
- Test coverage — see [Testing](Testing) for the highest-value gaps.
- Wiki content — every stub on the wiki is a pull request opportunity. See [Wiki Maintenance](Wiki-Maintenance) for the workflow.
- Bug reports with reproducible steps.

## Pull request flow

1. Open an issue first describing the change. This avoids rework if the maintainer has constraints in mind.
2. One feature or fix per PR — keeps reviews tight.
3. Include a clear description of what changed and why.
4. Ensure `xcodebuild -project scarf/scarf.xcodeproj -scheme scarf build` succeeds with zero warnings.

## Reporting issues

Open an issue at <https://github.com/awizemann/scarf/issues> with:

- What you expected to happen.
- What actually happened.
- macOS version and Hermes version.
- Steps to reproduce.
- The relevant log snippet from `~/.hermes/logs/errors.log` if applicable (redact secrets first).

## Documentation contributions

Two paths:

- **Small wiki edits** (typos, clarifications) — click **Edit** on any wiki page in the GitHub UI. Editing requires push access to the main repo.
- **Larger wiki changes** — clone the wiki directly (`git clone git@github.com:awizemann/scarf.wiki.git`) or open an issue describing what needs adding. See [Wiki Maintenance](Wiki-Maintenance) for the full workflow including the secret-scan policy.
- **Internal dev docs** (PRD, Hermes API discovery, raw architecture notes) live in `scarf/docs/` in the main repo and follow the normal PR flow.

## Code of conduct

Be kind, be specific, assume good faith. Disagreements about technical direction are welcome; personal attacks aren't.

---
_Last updated: 2026-04-20 — Scarf v2.0.1_
