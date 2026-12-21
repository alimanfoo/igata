# Development practices

Every change to igata follows these practices. This document is igata's
[statement of practices](../statement.md). igata adopts each of its own
practices with each of its recommendations, as they stand in the same
revision. Checks and Growth are practices particular to igata.

## Purpose

[purpose.md](purpose.md) states the problem that igata addresses, and
what it is to achieve. A change that would conflict with it revises it
first.

Practice: [Purpose](../purpose.md).

## Principles

[principles.md](principles.md) states the principles that guide igata's
choices. A change that departs from one says so, and why.

Practice: [Principles](../principles.md).

## Vocabulary

[vocabulary.md](vocabulary.md) defines igata's concepts and the terms
for them. Code, documents and issues use its terms, and a change that
introduces a concept or a term, or changes a meaning, amends it.

Practice: [Vocabulary](../vocabulary.md).

## Documentation

[documentation.md](documentation.md) states where each kind of
documentation is kept, the register in which it is written, and igata's
conventions for its documentation.

Practice: [Documentation](../documentation.md).

## Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

## Growth

A practice is added when a project's experience shows that it is needed.
A better adaptation can be proposed as a revision.
