# meta.cad.solidcraft repository plan

This file is the current source of truth for unfinished work in
`meta.cad.solidcraft`.

## Current accepted baseline

The repository exists as a deliberately small shared home for SolidCraft/CAD
conventions and templates.

The explicitly covered repository family and ownership boundaries are listed
in `README.md`; do not duplicate that inventory or transient repository state
in this plan.

No executable CI, verification, runtime or product-CAD implementation belongs
here.

## Active workstreams

### WS1 — shared repository documentation structure

Maintain small shared structural templates for:

- repository plans at `templates/docs/plan.md`;
- repository handoffs at `templates/docs/handoff.md`, consumed at
  `docs/handoff.md`;
- repository changelogs at `templates/docs/CHANGELOG.md`, with version plus ISO
  release date and generic change-domain classification.

The handoff is an entrypoint only. Current execution state remains in GitHub and
the consumer's `docs/plan.md`.

### WS2 — shared model-description contract

Forge #703 defines the canonical reusable `model.yml` description contract.
CAD #205 will adopt that contract once the owner decision is complete.

Keep this work descriptive only; build execution and generated verification
facts remain outside `model.yml`.

### WS3 — local Codex development workflow

Meta #18 defines the shared user workflow for moving implementation work out of
long ChatGPT sessions and into local VS Code + Codex while keeping repository
documents and GitHub as the durable handoff.

The shared contract covers:

- what the user opens in VS Code;
- ChatGPT, local Codex and GitHub responsibilities;
- the minimum user-facing repository command surface;
- safety requirements for starting work, checking, saving, opening PRs,
  requesting integration, synchronization, release and recovery.

The executable owner is a new focused repository,
`brainboxemb/tool.cad.git-project`. It starts with Forge as its first consumer
and must remain a small Git/GitHub workflow tool rather than inheriting the
older generic `tool.git-project` dependency/bootstrap architecture.

Meta owns only the workflow/command contract. Forge and other consumers retain
their repository-specific branch, build and merge policy.

## Open issue assignment

| Issue | Repository | Status | Next action |
| --- | --- | --- | --- |
| #18 | meta | now | Finish the shared workflow contract and bootstrap `tool.cad.git-project` with Forge as the first consumer. |
| #2 | meta | now | Continue coordination of tool.cad.ci API/architecture qualification without taking implementation ownership. |
| #1 | meta | now | Finish the shared Hugo-base decision before more CAD/Forge page divergence. |
| #205 | CAD | next | Adopt the canonical shared `model.yml` contract after Forge #703. |
| #204 | CAD | next | Remove derived SCPC command counts from model metadata. |
| #206 | CAD | later | Remove Forge-owned reference implementations from the product CAD repository. |

## Shared engineering principles

The repository now owns a small durable convention for runtime performance,
development-cycle performance and agent-manageable repository structure at
`docs/engineering-principles.md`. Concrete budgets and implementation remain
with consumer repositories.

## Recently completed

- Created `meta.cad.solidcraft` as a narrow owner for shared CAD/SolidCraft
  conventions.
- Established explicit language rules for maintained engineering text.
- Established the shared repository-plan structure.
- Established generic shared changelog guidance: actual version/date and
  separate public API, dependency, infrastructure, internal and documentation
  domains; documented the covered repository family in README.
- Established the shared `docs/handoff.md` convention with one complete copyable handoff-message block, and adopted it in Forge and the product CAD repository.

## Next checkpoint

Complete Meta #18 by finalizing the command contract, then bootstrap
`tool.cad.git-project` and prove the first Forge local VS Code + Codex flow.
