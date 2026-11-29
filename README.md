# meta.cad.solidcraft

Shared documentation conventions and small templates for the BrainboxEmb
SolidCraft/CAD repository family. These conventions are **generic** across the
repositories listed below: a Python library, CLI tool, Docker image, CI
repository and CAD model repository can all use the same changelog guidance.

This is not an implementation repository, portfolio-wide policy system or
second issue tracker.

## Repositories in scope

The following repositories are covered by the shared *documentation* conventions.
The table records their responsibilities, not their live status, version pins
or dependency graph.

| Repository | Responsibility |
| --- | --- |
| [`lib.py.solidcraft.forge`](https://github.com/brainboxemb/lib.py.solidcraft.forge) | Forge Python CAD modeling API and compiler |
| [`lib.py.solidcraft.cmd`](https://github.com/brainboxemb/lib.py.solidcraft.cmd) | Thin Python facade for native SolidCraft commands |
| [`2026-011-02.cad.solidcraft`](https://github.com/brainboxemb/2026-011-02.cad.solidcraft) | Product/project CAD models and catalog |
| [`lib.py.cad.ci`](https://github.com/brainboxemb/lib.py.cad.ci) | Reusable CAD-CI engine and build logic |
| [`tool.cad.ci`](https://github.com/brainboxemb/tool.cad.ci) | Thin CAD-CI command/workflow adapter |
| [`tool.cad.ci.test`](https://github.com/brainboxemb/tool.cad.ci.test) | External acceptance of released CAD-CI |
| [`lib.py.cad.verification`](https://github.com/brainboxemb/lib.py.cad.verification) | Reusable CAD verification contracts/adapters |
| [`docker.cad.solidcraft`](https://github.com/brainboxemb/docker.cad.solidcraft) | Versioned SolidCraft and reference runtime images |
| [`tool.py.lib.ci`](https://github.com/brainboxemb/tool.py.lib.ci) | Generic Python library-CI tooling used by this family |
| [`tool.py.lib.ci.test`](https://github.com/brainboxemb/tool.py.lib.ci.test) | External acceptance for generic Python library CI |
| [`tool.cad.git-project`](https://github.com/brainboxemb/tool.cad.git-project) | Safe local Git/GitHub workflow for CAD/Forge development |

"Covered" means these repositories can share documentation structure and
changelog guidance. It does **not** mean all eleven use every template, that meta
owns their implementation, or that generic tooling becomes CAD-specific.

Additional repositories are included only by an explicit update to this list;
being owned by the same GitHub account alone is not sufficient.

## Shared engineering principles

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
