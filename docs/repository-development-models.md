# Repository development models

Use only as much branch, CI and integration infrastructure as the repository
actually needs.

## Light model

Use the light model when:

- one permanent source lane is sufficient;
- the normal local test gate is deterministic and cheap enough to run routinely;
- there is no separate integration/qualification lane;
- there is no development-versus-stable generated publication state;
- focused work-branch build selection is not required.

Typical shape:

```text
main
```

Normal maintainer work may happen directly on `main` after the cheap local
gate is green. A short-lived branch/PR remains available when a change needs
separate review, but it does not justify a permanent `dev` branch by itself.

Expected baseline:

- one permanent source branch: `main`;
- fast local tests;
- simple CI;
- no permanent `dev` or `exp`;
- no `build.yml` without a demonstrated selection need;
- no permanent-lane promotion or synchronization machinery.

`template.cad.tool-project` is the current acceptance owner for this model.

## Integrated model

Use the integrated model only when a repository has a demonstrated need for
separate integration lanes, selective qualification or durable generated
evidence.

Typical shape:

```text
short-lived work
      |
      v
     dev ----> main
      ^
      |
     exp        optional
```

Expected capabilities may include:

- stable `main`;
- permanent `dev`;
- optional permanent `exp`;
- focused work-branch selection;
- owner-local fast tests plus broader integration/runtime qualification;
- repository-owned merge/integration policy;
- explicit permanent-branch synchronization;
- development/stable generated evidence.

Forge/library-style repositories use `template.cad.library` as their
infrastructure acceptance owner.

CAD model projects use `template.cad.model-project`.

## Selection rule

Prefer the light model until a concrete requirement needs the integrated model.

Unit tests alone do not justify permanent `dev`/`exp` branches, focused
`build.yml` selection or promotion machinery.

Signals for the integrated model include:

- materially expensive runtime/integration qualification;
- several independently integrated owners;
- a durable experimental lane;
- focused selection needed for acceptable feedback time;
- generated evidence that has distinct development/stable lifecycles;
- a real stable-promotion checkpoint.

The consumer repository owns its concrete test budgets and branch details.

## Template-first rule

Reusable repository infrastructure is implemented and accepted in the matching
template before a production consumer adopts it.

Current ownership:

| Repository type | Acceptance template |
| --- | --- |
| Light CAD support/tool repository | `template.cad.tool-project` |
| Forge/library-style CAD repository | `template.cad.library` |
| CAD model project | `template.cad.model-project` |

For the local Git workflow the proven chain is:

```text
template.cad.tool-project
        |
        v
tool.cad.git-project
        |
        v
template.cad.library
        |
        v
lib.py.solidcraft.forge
```

A consumer may expose a requirement, but reusable infrastructure is moved to
the appropriate template and proven there before consumer adoption.

When a consumer discovers a generic infrastructure defect, fix and prove the
generic behavior in the owning template first, then update the consumer.

Do not copy the most complex repository model into every repository by default.
