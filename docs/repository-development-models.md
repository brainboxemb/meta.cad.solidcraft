# Repository development models

This document defines two repository-development models for the SolidCraft/CAD
repository family.

The goal is to use only as much branch, CI and merge infrastructure as the
repository actually needs.

## Model A — light repository

Use the light model for small tools and supporting repositories where:

- one maintainer/source lane is sufficient;
- local tests are deterministic and cheap enough to run routinely;
- there is no separate integration qualification lane;
- there is no generated build/publication state that needs promotion;
- repository changes have a small, well-tested surface.

Typical shape:

```text
main
```

Normal work may happen directly on `main`.

A short-lived branch/PR remains available for an unusually risky, review-heavy
or externally contributed change, but it is not the normal development path and
does not justify a permanent `dev` branch.

Expected infrastructure:

- one permanent source branch: `main`;
- fast local unit/structural tests;
- simple CI on pushes to `main`;
- optional PR CI;
- no permanent `dev` or `exp`;
- no `build.yml` unless a demonstrated focused-build need exists;
- no promotion or synchronization workflow between permanent source lanes.

A failed post-push CI run is repaired forward on `main`; the model depends on
local tests being cheap enough to catch normal mistakes before push.

### Test-cost criterion

The exact test budget belongs to the repository, not this shared document.

As a practical selection heuristic, the normal local gate for a light
repository should feel like an ordinary development command measured in
seconds, not a qualification workflow measured in minutes.

For the current `tool.cad.git-project` prototype, the first nine tests ran in:

- 0.275 seconds on the Ubuntu GitHub runner;
- 3.642 seconds on the Windows GitHub runner.

The complete GitHub workflow took roughly 27 seconds because runner checkout,
Python setup and package installation dominate the actual test execution.

That profile supports the light model.

## Model B — integrated repository

Use the integrated model when the repository genuinely needs a separate
development/integration lane or selective qualification.

Typical shape:

```text
          issue/*
             |
             v
exp <----> dev ----> main
            |
            +--> build/test selection
            +--> integration qualification
```

`exp` is optional. `dev` and `main` have distinct roles.

Expected infrastructure may include:

- stable `main`;
- permanent `dev`;
- optional permanent `exp`;
- short-lived work branches;
- `ci.yml` for repository/build configuration;
- `build.yml` for explicit focused work-branch selection;
- policy-owned integration and merge-method selection;
- explicit promotion and permanent-lane synchronization rules;
- owner-local fast tests plus outer integration/runtime qualification;
- generated build evidence or publication state where the repository requires
  it.

Forge and `template.cad.model-project` are examples of repositories whose
current requirements justify this class.

Do not adopt this model merely because another repository uses it. Permanent
lanes and selective build machinery carry maintenance and user cost.

## Choosing a model

Prefer the light model unless a concrete requirement needs the integrated
model.

Signals that justify the integrated model include:

- several independently owned modules/models need integration before stable
  release;
- real runtime/container qualification is materially more expensive than local
  unit tests;
- work-branch selection is needed to keep feedback practical;
- permanent generated evidence differs between development and stable scopes;
- experimental work needs a durable lane separate from normal development;
- stable releases/promotions require an explicit accepted-development
  checkpoint.

The presence of unit tests alone does not justify `dev`, `exp`,
`ci.yml` or `build.yml`.

## Template-first infrastructure rule

Shared repository infrastructure is proven in a template project before a
production consumer becomes the first implementation.

This rule applies at every repository class boundary. A pattern proven in the
light tool template is not automatically considered proven for a Forge/library
repository with a different branch and CI model.

For the current local Codex/Git workflow the required chain is:

```text
template.cad.tool-project
        |
        | prove light repository/test baseline
        v
tool.cad.git-project
        |
        | implement and prove cad-git behavior
        v
template.cad.library
        |
        | prove main/dev/exp + build.yml + VS Code integration
        v
lib.py.solidcraft.forge
```

Forge must never be the first consumer of a new reusable library-repository
infrastructure behavior.

For CAD model-project infrastructure the equivalent consumer path starts at
`template.cad.model-project` before the product CAD repository adopts it.

This applies to branch policy, CI shape, local developer tooling integration,
build selection, publication layout and similar repository infrastructure.

A consumer may expose a concrete need, but the reusable implementation moves to
the appropriate template before consumer adoption.

## Template owners

Current mapping:

| Repository type | Template |
| --- | --- |
| CAD model project | `template.cad.model-project` |
| Forge/library-style CAD repository | `template.cad.library` |
| Light CAD support/tool repository | `template.cad.tool-project` |

`template.cad.tool-project` is the implementation/acceptance owner for the
light model.

`tool.cad.git-project` PR #1 remains a command prototype until it adopts the
accepted light-template baseline.

The reusable `cad-git` integration for Forge/library repositories is tracked
in `template.cad.library` #124 and must be accepted there before Forge adopts
it.

## Adoption discipline

When a template pattern is accepted:

1. keep the template as the implementation reference;
2. adopt it in the consumer with the smallest repository-specific delta;
3. keep consumer-specific product behavior out of the template;
4. if the consumer discovers a generic infrastructure defect, fix/prove it in
   the template first, then update the consumer;
5. when crossing into another repository class, prove the integration again in
   that class's template before the real consumer.

This avoids slowly creating different branch/CI conventions in every repository.
