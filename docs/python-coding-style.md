# Shared Python coding style

This document defines the small shared Python coding baseline for maintained
Python code in the SolidCraft/CAD repository family.

It applies to library code, tools, developer/support scripts and tests unless a
repository documents a narrower exception. Generated and vendored code are
outside this contract.

## Baseline

Use the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
as the general Python style baseline. PEP 8 and PEP 257 remain the underlying
language conventions.

Do not copy the full Google guide into consumer repositories. Repository-local
guidance should document only stronger architecture/ownership rules or explicit
exceptions.

## Definition order: public/high-level first

Python source must read from contract toward implementation detail. Follow the
top-down / stepdown rule so a reader sees what a module or class provides before
the private mechanics that support it.

For a normal module, use this order:

1. module docstring;
2. imports;
3. constants and values/types required at definition time;
4. public or primary high-level classes;
5. public/high-level functions and constructors;
6. internal classes;
7. private helper functions;
8. export declarations such as `__all__`.

Do not place a private helper above later public/high-level definitions merely
because those definitions call it. Python resolves ordinary global function
names when the function or method executes.

Inside a class, apply the same principle where reordering is behavior-neutral:
public/high-level methods first, private implementation helpers afterwards.

The goal is not alphabetical ordering. Keep related public behavior together in
the order a reader needs to understand it, followed by the supporting detail.

## Definition-time exceptions

A private support definition may appear earlier only when Python genuinely
requires it while creating a later definition. Typical examples are:

- a base class;
- a decorator;
- a metaclass or class-body expression;
- a value used directly in a class body;
- a function/default value evaluated while a later function or class is being
  defined;
- another explicit import-cycle or definition-time constraint that cannot be
  removed without harming the owning architecture.

Keep exceptions narrow and obvious. A helper used only at runtime is not a
definition-time exception.

## Public names and source order

Source position does not make a Python name public. Public API exposure remains
owned by the repository's normal package/facade/export contract.

Use the normal underscore convention for implementation-only names. Do not make
a helper public merely to place it earlier in a file.

## Architecture and ownership

Repository-specific architecture and ownership rules may be stronger than this
shared style baseline. They take precedence where generic source ordering would
blur an ownership boundary.

Do not use the stepdown rule to justify moving behavior into the wrong module or
adding pass-through wrappers. Put behavior in its real owner first; then order
that owner's source from high level to detail.

## Tooling and enforcement

Each consuming repository owns its own formatter, linter, static tests and CI.

General-purpose tools such as Ruff, Pylint, Black or type checkers may enforce
normal Python quality, but repositories should use a small AST/static check when
they need to enforce architecture-aware definition ordering. Such checks should
allow documented definition-time exceptions and avoid brittle exact-line or
formatting rules.

A style-only reorder must preserve runtime behavior and public signatures.
Behavioral or architectural changes discovered during cleanup belong in their
own logical change.
