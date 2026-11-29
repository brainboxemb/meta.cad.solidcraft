# Local Codex development workflow

This document defines the shared user workflow for developing SolidCraft/CAD
repositories with ChatGPT, local VS Code + Codex and GitHub.

The goal is simple: repository work should not require the user to remember raw
Git sequences, branch integration methods or long chat history.

## Responsibility split

### ChatGPT

Use ChatGPT mainly for:

- architecture and API decisions;
- change/design work;
- planning and review;
- inspecting live GitHub state;
- choosing the next meaningful work block.

Accepted constraints and work state belong in repository documents and GitHub,
not only in a long conversation.

### VS Code + Codex

Use local Codex mainly for:

- reading the checked-out repository and its maintained guidance;
- implementing one accepted work block;
- running local tests and focused checks;
- updating code and repository-owned documentation;
- preparing the work for review.

Open the **repository root** in VS Code. Do not open only a package, module or
model subdirectory when the agent needs repository policy and build context.

### Repository and GitHub

The repository is the durable handoff boundary between ChatGPT and local
Codex.

GitHub provides the shared observable state:

- issues track logical changes;
- branches contain work;
- pull requests expose changes for review;
- CI provides remote acceptance evidence;
- repository-owned merge/release workflows remain authoritative.

The intended loop is:

```text
ChatGPT
  architecture / design / review
        |
        v
repository documents + GitHub issue
        |
        v
VS Code + Codex
  implementation / tests
        |
        v
branch + PR + CI
        |
        v
ChatGPT or next local work block
```

A fresh chat should be able to continue by reading the repository and live
GitHub state. It should not need a copied transcript of previous implementation
work.

## What to open

For Forge, open:

`brainboxemb/lib.py.solidcraft.forge`

at the repository root.

The same principle applies to other repositories. Codex should be able to see
at least the repository guidance, current plan, build/test configuration and
the implementation owners involved in the change.

A normal first instruction can be:

> Work on issue #<number>. Read AGENTS.md and the maintained repository
> documents first. Inspect the current Git state before changing anything.
> Implement only the selected work, run the relevant local tests and use the
> repository's safe workflow commands. Do not choose a merge method yourself.

## Executable owner

The shared executable helper is owned by:

`brainboxemb/tool.cad.git-project`

The accepted first stable version is `v0.1.0`.

The tool is deliberately separate from the older generic `tool.git-project`.
It owns safe local Git/GitHub workflow only. It does not own CAD compilation,
consumer merge policy, release publication or dependency/bootstrap
orchestration.

Consumer repositories provide a small machine-readable policy contract. The
tool validates that policy and performs only the local operations it owns.

Reusable Forge/library integration is proven in
`brainboxemb/template.cad.library` before Forge adopts it.

## Accepted user-facing command surface

The stable `v0.1.0` command surface is intentionally small.

### `cad-git status`

Read-only explanation of the current repository state and next safe local
action.

### `cad-git start <issue>`

Start normal issue work from the consumer-configured base branch.

It refuses unsafe dirty or already-short-lived starting states and updates a
permanent base only by fast-forward.

### `cad-git focus ...`

Set branch-local focused build/test selection through an explicit consumer
adapter.

For Forge/library-style repositories the accepted adapter is
`cad-library-v1`; it writes the complete known `build.yml` schema and
validates selected repository owners instead of patching arbitrary YAML.

### `cad-git save <message>`

Show the paths being saved, create a normal commit and publish the short-lived
branch with a normal push.

It refuses permanent branches, unresolved conflicts, configured forbidden
paths and unexpected upstreams. It never force-pushes.

### `cad-git pr`

Create or show the issue pull request after requiring a clean, fully pushed
issue branch.

GitHub interaction uses the official authenticated `gh` CLI.

### `cad-git finish`

Require a matching open PR and green/skipped checks, then request the
consumer-owned integration command.

For the current library/Forge merge-policy model that command is `/merge`.

The tool stops after requesting integration. It never chooses or executes
squash, merge commit or rebase itself.

### `cad-git recover [--issue N]`

Handle only explicitly safe recovery cases.

`recover --issue N` preserves accidental tracked and untracked work from a
permanent branch, creates the normal issue branch from the current configured
development base and reapplies that work there.

`recover` without an issue may fast-forward a clean branch that is only
behind its expected remote.

Conflicts, divergent history, destructive reset, rebase and force-push remain
outside the normal recovery path.

## What is deliberately not a cad-git command

Local implementation tests remain owned by the repository. Codex or a VS Code
task runs the appropriate owner-local command; `cad-git` does not duplicate
the consumer test system.

Permanent-branch synchronization remains a repository-policy decision. The
helper may safely prepare or recover local state, but it does not invent when a
consumer must synchronize permanent lanes.

Release preparation/publication remains owned by the consumer repository.
Forge, library repositories and light tool repositories have different release
contracts. `cad-git` therefore does not replace those release owners with a
generic release command.

This boundary is intentional: the local tool hides routine Git mechanics
without becoming another CI/merge/release framework.

## Consumer policy mapping

A complex Forge/library-style repository typically configures:

- stable `main`;
- permanent `dev`;
- optional permanent `exp`;
- issue branches such as `issue/<number>`;
- branch-local `build.yml` focus;
- repository-owned `/merge` integration.

A light repository may have only permanent `main` and cheap local tests.

The repository model must match the actual risk and qualification cost. Shared
infrastructure is implemented in the matching template before consumer
adoption.

## User experience

A normal complex-repository change should be close to:

```text
open repository root in VS Code
ask Codex to work on issue #812

cad-git status
cad-git start 812
cad-git focus --module <owner>

# Codex edits and runs repository-owned tests

cad-git save "work: issue 812"
cad-git pr

# after CI/review
cad-git finish
```

If work was accidentally started on a permanent branch:

```text
cad-git recover --issue 812
```

The user should normally choose an intent-level action, not reconstruct a raw
Git procedure from memory.
