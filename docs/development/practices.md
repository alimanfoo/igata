# Development practices

Every change to igata follows these practices, and corrects each
document that it makes inaccurate or incomplete. This document is
igata's [statement of practices](../statement.md). It takes igata's
practices as they stand in the same revision, and adopts each with each
of its recommendations.

## Purpose

igata states the problem that it addresses, and what it is to achieve,
in [purpose.md](purpose.md), following the [Purpose](../purpose.md)
practice.

## Principles

igata states the principles that guide its choices in
[principles.md](principles.md), following the
[Principles](../principles.md) practice.

## Vocabulary

igata defines its concepts and the terms for them in
[vocabulary.md](vocabulary.md), following the
[Vocabulary](../vocabulary.md) practice.

## Documentation

igata's [documentation guide](documentation.md) states where each kind
of documentation is kept, the register of each kind, which documents are
maintained, and igata's own conventions for its documentation, following
the [Documentation](../documentation.md) practice.

## Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

## Growth

A practice is added when a project's experience shows that it is needed.
A better adaptation can be proposed as a revision.
