# Development practices

Every change to igata follows these practices. This document is igata's
[statement of practices](../practices.md). It takes igata's practices as
they stand at the same commit, and adopts each with each of its
recommendations.

## Purpose

igata states the problem that it addresses, and what it is to achieve,
in [purpose.md](purpose.md), following the [Purpose](../purpose.md)
practice.

## Product

igata states what its product is in [product.md](product.md), following
the [Product](../product.md) practice.

## Principles

igata states the principles that guide its choices in
[principles.md](principles.md), following the
[Principles](../principles.md) practice.

## Vocabulary

igata defines its concepts and the terms for them in
[vocabulary.md](vocabulary.md), following the
[Vocabulary](../vocabulary.md) practice.

## Documentation

igata guides the writing of its documentation in its
[documentation guide](documentation.md), following the
[Documentation](../documentation.md) practice.

## Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

## Growth

A practice is added or revised when a project's experience shows that it
is needed.
