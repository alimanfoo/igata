# Development practices

Every change to igata follows these practices. This document is igata's
[statement of practices](../practices.md). It takes igata's practices as
they stand at the same commit, and adopts each with each of its
recommendations.

## Documentation

The [documentation guide](documentation.md) guides those who write
igata's documentation. It follows the
[Documentation](../documentation.md) practice.

## Purpose

[purpose.md](purpose.md) states the problem that igata addresses, and
what it is to achieve. It follows the [Purpose](../purpose.md) practice.

## Product

[product.md](product.md) states what igata makes, for whom, and which
parts of the repository make it. It follows the [Product](../product.md)
practice.

## Principles

[principles.md](principles.md) states the principles that guide igata's
choices. It follows the [Principles](../principles.md) practice.

## Vocabulary

[vocabulary.md](vocabulary.md) defines igata's concepts and the terms
for them. It follows the [Vocabulary](../vocabulary.md) practice.

## Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

## Growth

A practice is added or revised when a project's experience shows that it
is needed.
