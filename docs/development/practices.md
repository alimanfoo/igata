# Development practices

Every change to Igata follows these practices. This document is Igata's
[statement of practices](../practices/practices.md). It takes each
practice that it lists as the practice stands at the same commit, and
adopts it with each of its recommendations.

## Documentation

The [documentation guide](documentation.md) guides those who write
Igata's documentation. It follows the
[Documentation](../practices/documentation.md) practice.

## Purpose

[purpose.md](purpose.md) states the problem that Igata addresses, and
what it is to achieve. It follows the [Purpose](../practices/purpose.md)
practice.

## Product

[product.md](product.md) states what Igata makes, for whom, and which
parts of the repository make it. It follows the
[Product](../practices/product.md) practice.

## Behaviour

[behaviour.md](behaviour.md) describes what Igata is meant to do for its
users. It follows the [Behaviour](../practices/behaviour.md) practice.

## Principles

[principles.md](principles.md) states the principles that guide Igata's
choices. It follows the [Principles](../practices/principles.md)
practice.

## Vocabulary

[vocabulary.md](vocabulary.md) defines Igata's concepts and the terms
for them. It follows the [Vocabulary](../practices/vocabulary.md)
practice.

## Release

[release.md](release.md) states how a release of Igata is made. It
follows the [Release](../practices/release.md) practice.

## Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

## Pull requests

Title each pull request with what it changes, and name in the title each
practice that it changes. A release's notes are made from these titles,
and projects that follow Igata read them to learn which practices
changed.

## Growth

Igata grows from use. A project that adapts a practice records each
change and its reason in its statement of practices. An adaptation that
would serve other projects is proposed to Igata as an issue, and so is a
practice that several projects keep on their own. A practice is added or
revised when that experience shows that it is needed; until then, it
waits as an issue.
