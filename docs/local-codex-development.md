# Local Codex development workflow

This document defines the shared user workflow for developing SolidCraft/CAD
repositories with ChatGPT, VS Code and local Codex.

It is intentionally user-facing. The goal is that the user should not need to
remember repository-specific Git mechanics or merge methods.

## Roles

### ChatGPT

Use ChatGPT for:

- architecture and API discussion;
- change/design documents;
- repository plans;
- reviewing a completed local implementation;
- inspecting GitHub state and deciding the next work block.

Repository documents and GitHub state are the handoff boundary. Do not rely on
a long chat transcript as the only source of implementation context.

### VS Code + Codex

Use local Codex for:

- reading the checked-out repository;
- implementing one accepted work block;
- running local tests and focused checks;
- updating code and repository-owned documentation;
- preparing the work for review.

Codex should work from the repository state and its maintained documents rather
than requiring a copy of the complete ChatGPT discussion.

### GitHub

GitHub remains the shared observable state:

- issues define the tracked change;
- branches contain work;
- pull requests expose the implementation for review;
- CI provides accepted remote evidence;
- repository merge-policy automation decides how integration happens.

## Forge: what to open in VS Code

For normal Forge development, clone or open the repository:

`brainboxemb/lib.py.solidcraft.forge`

Open the **repository root** in VS Code, not only `cadlib/` or a model
subdirectory.

The root is important because Codex must be able to see:

- `AGENTS.md` — repository rules and branch/merge policy;
- `docs/plan.md` — current planned work;
- `docs/architecture.md` — architecture;
- `docs/requirements.md` — requirements;
- `docs/development.md` — Forge development rules;
- `build.yml` and `ci.yml` — focused branch/build selection;
- `cadlib/`, `modules/`, `models/` and `api-probes/` — implementation
  owners.

Keep the VS Code Explorer, Source Control view and Codex panel available. Use
the integrated terminal for repository commands and test output.

## Starting a Forge work session

The intended user flow is:

1. open the Forge repository root in VS Code;
2. open the Codex panel;
3. tell Codex which issue/change/work block to implement;
4. let Codex first inspect the repository state and required documentation;
5. let the repository helper command create/switch to the correct work branch;
6. implement and test the requested work block;
7. inspect the diff and test result;
8. let the helper command push/open or update the pull request;
9. return to ChatGPT for review when architectural or acceptance review is
   useful.

A suitable first Codex instruction is:

> Work on Forge issue #<number>. Read AGENTS.md, the current main version of
> docs/plan.md, docs/architecture.md, docs/requirements.md and
> docs/development.md first. Inspect the current Git state before changing
> anything. Implement only the accepted work block, run the relevant tests and
> prepare the branch/PR according to repository policy. Do not choose a merge
> method yourself.

This is deliberately small. The repository should provide the implementation
context.

## Git should be a user workflow, not a memory test

The user should not need to remember:

- whether work starts from `dev`, `exp` or `main`;
- the allowed branch prefix;
- whether a branch needs focused `build.yml` selection;
- whether an integration is squash or merge commit;
- whether permanent branches should be synchronized;
- which merge method applies to release work;
- whether a source branch is safe to remove.

Those rules remain repository policy. Local helper tooling should inspect the
repository and perform or request only allowed actions.

## Tool owner

The executable implementation is owned by a new focused repository:

`brainboxemb/tool.cad.git-project`

This is intentionally separate from the older generic `tool.git-project`.
The new tool starts with the current SolidCraft/CAD workflow as its only scope
and must not inherit legacy dependency/bootstrap or Moon behavior merely
because an older repository already contains generic Git tooling.

`meta.cad.solidcraft` owns the shared workflow and user contract.
`tool.cad.git-project` owns the executable local Git/GitHub helper.
Consumer repositories such as Forge own their branch rules, build selection and
other repository-specific policy.

## Required local command surface

The first implementation should provide a small human-facing command surface
with these actions.

### `status`

Show, in plain language:

- repository;
- current branch;
- dirty/clean state;
- related issue/PR if known;
- base/integration target;
- whether local and remote branches differ;
- focused build/test selection if relevant;
- next safe action.

This command must not modify the repository.

### `start <issue>`

Start normal issue work safely.

It should:

- require a clean or explicitly saved working tree;
- fetch current remote state;
- determine the correct source lane from repository policy;
- update the local base branch safely;
- create the accepted short-lived branch name;
- update branch-local focused build selection when the repository requires it;
- print what was done.

It must not silently rebase a shared permanent branch.

### `check`

Run the cheapest reliable local checks for the changed owner(s).

It should prefer owner-local unit/structural tests and only invoke expensive
runtime/container checks when required by the change.

### `save [message]`

Safely record current work.

It should:

- show changed files first;
- reject obvious generated/unexpected files;
- create a normal local commit;
- push the current work branch;
- never force-push a permanent shared branch.

The implementation may allow Codex to propose the commit message, but the
operation remains reviewable.

### `pr`

Open or update the pull request with:

- linked issue/change;
- concise summary;
- tests run;
- known limitations;
- correct base branch.

### `finish`

Prepare a completed change for integration.

It should:

- require a suitable pull request;
- verify required checks;
- invoke the repository-owned merge-policy path;
- never call direct GitHub merge or choose squash/merge/rebase itself;
- stop and explain when policy rejects the integration.

For Forge and the current CAD repository this means using the existing
policy-owned `/merge` command.

### `sync`

Synchronize permanent branches only when repository policy says the content
requires it.

It must not create routine `main -> dev` traffic merely to copy a promotion
merge commit.

### `release <version>`

Prepare a release through the repository's existing release owner.

It should validate the source lane and allowed release-only changes and then
use the repository-owned release/merge workflow. It must not create tags or
GitHub Releases directly when the owner workflow already exists.

### `recover`

Explain and perform safe recovery for common states such as:

- changes made on the wrong local branch;
- uncommitted work blocking a branch switch;
- local branch behind remote;
- rejected push;
- merge-policy conflict path.

Recovery should default to preserving work. Destructive reset, history rewrite
or force push must require an explicit exceptional path and must never be the
normal answer to a user mistake.

## Script ownership

`tool.cad.git-project` owns the executable implementation of the command
surface above.

The helper must remain small and Git/GitHub-focused:

- no CAD compiler/build implementation;
- no Forge compiler logic;
- no copied merge-policy implementation;
- no generic dependency/bootstrap framework;
- no requirement to adopt the legacy `tool.git-project` configuration model.

Repository-specific configuration or thin adapters stay with the consumer when
needed. The helper should read consumer policy/configuration rather than
hard-code one Forge branch model globally.

Forge is the first consumer and vertical slice. The CAD catalog follows only
after the Forge flow is proven.

## Forge-specific mapping

Current Forge policy includes `main`, `dev` and optional `exp`.

Normal product work starts from `dev`; experimental work may target `exp`.
Canonical plan reconciliation is a special stable-governance path from
`main`. Release branches start from stable `main`.

All source-branch integrations use the Forge merge-policy workflow. The local
helper therefore prepares and requests integration but does not choose the
merge method.

## CAD-specific mapping

The current CAD catalog has permanent source branches `main` and `dev`.
Normal short-lived work starts from `dev`.

The helper must also handle branch-local focused build selection required by the
CAD repository before implementation starts.

As with Forge, integration is requested through the repository-owned merge
policy rather than selected locally.

## Desired user experience

A normal Forge change should eventually feel approximately like:

```text
open VS Code
open lib.py.solidcraft.forge
ask Codex to work on issue #812

cad-git status
cad-git start 812
# Codex edits and tests
cad-git check
cad-git save
cad-git pr

# after review / CI
cad-git finish
```

The executable name `cad-git` is the proposed short local command. The
repository name remains `tool.cad.git-project`. A PowerShell launcher may be
used on Windows, but the user-facing actions and semantics should remain the
same across supported local environments.
