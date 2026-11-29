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

### WS3 — repository development models

Meta #20 defines two repository-development models:

- light: one permanent `main`, fast local tests and simple CI;
- integrated: `main` + `dev` + optional `exp`, focused build selection and
  explicit integration/promotion behavior where the repository requires it.

New reusable repository infrastructure is proven in the appropriate template
project before production consumer adoption.

The current template mapping is:

- `template.cad.model-project` for CAD model-project infrastructure;
- `template.cad.library` for Forge/library-style infrastructure;
- proposed `template.cad.tool-project` for light CAD support/tool repositories.

## Open issue assignment

| Issue | Repository | Status | Next action |
| --- | --- | --- | --- |
| #20 | meta | now | Accept the light/integrated models and staged template-first rule. `template.cad.tool-project` is now green; next adopt it in `tool.cad.git-project`, then prove `cad-git` integration in `template.cad.library` #124 before Forge. |
| #2 | meta | now | Continue coordination of tool.cad.ci API/architecture qualification without taking implementation ownership. |
| #1 | meta | now | Finish the shared Hugo-base decision before more CAD/Forge page divergence. |
| #205 | CAD | next | Adopt the canonical shared `model.yml` contract after Forge #703. |
| #204 | CAD | next | Remove derived SCPC command counts from model metadata. |
| #206 | CAD | later | Remove Forge-owned reference implementations from the product CAD repository. |

## Shared engineering principles

The repository owns small durable conventions for runtime performance,
development-cycle performance and agent-manageable repository structure at
`docs/engineering-principles.md`.

Repository development shape is selected through
`docs/repository-development-models.md`. Concrete test budgets and
implementation remain with their owning repositories/templates.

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

Accept Meta #20. The light template baseline is now proven; next adopt it in
`tool.cad.git-project`. After the command workflow is accepted, prove its
library-repository integration in `template.cad.library` #124 before Forge.
