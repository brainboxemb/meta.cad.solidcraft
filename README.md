# meta.cad.solidcraft

Shared documentation conventions and small templates for the BrainboxEmb
SolidCraft/CAD repository family. These conventions are **generic** across the
repositories listed below: a Python library, CLI tool, Docker image, CI
repository and CAD model repository can all use the same changelog guidance.

This is not an implementation repository, portfolio-wide policy system or
second issue tracker.

## Repository overview

**[CAD repository overview](docs/repositories.md)** — grouped links and one-line responsibilities for the SolidCraft/CAD repository family, including model projects, tools, libraries, CI, templates and earlier experiments. The page also identifies the existing explicit documentation-convention scope (†); navigation links do not extend that scope.

The [public overview page](https://brainboxemb.github.io/meta.cad.solidcraft/) is generated from the same Markdown source. The Pages workflow builds only the overview, stores the rendered site on the `gh-pages` branch, and deploys it when Pages is enabled. In Settings → Pages select **GitHub Actions** and run **Repository overview Pages** once to activate automatic deployment. Update only `docs/repositories.md` on main; never edit generated HTML.

## Shared engineering principles

- [`docs/python-coding-style.md`](docs/python-coding-style.md) — shared Python baseline for libraries, tools and support scripts: Google Python Style Guide plus mandatory public/high-level-first stepdown ordering.
- [`docs/engineering-principles.md`](docs/engineering-principles.md) —
  cross-repository constraints for runtime performance, development-cycle
  performance and agent-manageable structure. Consumer repositories own the
  concrete implementation and measurements.
- [`docs/local-codex-development.md`](docs/local-codex-development.md) —
  user-facing workflow for ChatGPT planning/review, local VS Code + Codex
  implementation and policy-safe repository/GitHub handoff.
- [`docs/repository-development-models.md`](docs/repository-development-models.md) —
  selection between the light main-only and integrated repository models,
  including template-first infrastructure adoption.

## Shared website styling

- [`docs/hugo-pages-styling.md`](docs/hugo-pages-styling.md) — common
  Hugo/Hextra visual baseline, page-specific presentation boundaries and
  rendered-page verification for CAD, Forge and CAD Reference.

## Shared templates

- [`templates/docs/plan.md`](templates/docs/plan.md) — structural guide
  for current unfinished work (`docs/plan.md`).
- [`templates/docs/log.md`](templates/docs/log.md) — optional retained
  historical/evidence context (`docs/log.md`).
- [`templates/docs/handoff.md`](templates/docs/handoff.md) — structural guide
  for a session-entrypoint handoff (`docs/handoff.md`).
- [`templates/docs/CHANGELOG.md`](templates/docs/CHANGELOG.md) — generic release
  changelog structure and guidance for API, dependencies, infrastructure,
  internal implementation and documentation, with actual version/date history.

Use a template only when it fits the repository. Repository-specific facts,
release history, current plans and ownership decisions stay with the repository.

## Boundaries

This repository owns only small reusable documentation templates, shared
SolidCraft/CAD documentation conventions and descriptive cross-repository
metadata contracts (for example, a shared `model.yml` definition once agreed).

It does not own Forge, SCPC or product CAD implementations, CAD-CI/verification
execution, Docker runtimes, generated publications, Git/dependency tooling, or
generic portfolio governance. Their existing owner repositories remain
authoritative.

## Start here

- [`AGENTS.md`](AGENTS.md) — maintenance instructions and language rules.
- [`docs/plan.md`](docs/plan.md) — unfinished work in this meta repository.
- [`docs/local-codex-development.md`](docs/local-codex-development.md) —
  practical local development workflow and required safe command surface.
- [`docs/repository-development-models.md`](docs/repository-development-models.md) —
  choose the repository model before adding branch/CI infrastructure.

Prefer links over copied policy and add a shared rule only when there is real
cross-repository need.
