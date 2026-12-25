# Development practices

Every change to Igata follows these practices. This document is Igata's
[statement of practices](../practices/state-your-development-practices.md).
Igata takes each practice listed here as it stands at the same commit,
and adopts it with all of its recommendations.

## Define Documentation Conventions

The [documentation guide](documentation.md) guides those who write
Igata's documentation. It follows the
[Define Documentation Conventions](../practices/define-documentation-conventions.md)
practice.

## State Your Purpose

[purpose.md](purpose.md) states the problem that Igata addresses, and
what it aims to achieve. It follows the
[State Your Purpose](../practices/state-your-purpose.md) practice.

## Define Your Product

[product.md](product.md) states what Igata makes, for whom, and which
parts of the repository make it. It follows the
[Define Your Product](../practices/define-your-product.md) practice.

## Describe Product Behaviour

[behaviour.md](behaviour.md) describes what Igata is meant to do for its
users. It follows the
[Describe Product Behaviour](../practices/describe-product-behaviour.md)
practice.

## State Your Principles

[principles.md](principles.md) states the principles that guide Igata's
choices. It follows the
[State Your Principles](../practices/state-your-principles.md) practice.

## Keep a Vocabulary

[vocabulary.md](vocabulary.md) defines Igata's concepts and the terms
for them. It follows the
[Keep a Vocabulary](../practices/keep-a-vocabulary.md) practice.

## Define an Agent Boot Sequence

`AGENTS.md` states the steps that a coding agent takes at the start of
each session, and again after its context is compacted. It follows the
[Define an Agent Boot Sequence](../practices/define-an-agent-boot-sequence.md)
practice.

## Document Your Release Process

[release.md](release.md) states how a release of Igata is made. It
follows the
[Document Your Release Process](../practices/document-your-release-process.md)
practice.

## Keep a Changelog

[changelog.md](../changelog.md) records each change to Igata that its
users would notice. It follows the
[Keep a Changelog](../practices/keep-a-changelog.md) practice.

## Add Automated Checks

[checks.md](checks.md) states where Igata's automated checks are
defined, when they run, and what prevents them from being bypassed. It
follows the [Add Automated Checks](../practices/add-automated-checks.md)
practice.

## Keep a Navigation Index

uncoded generates an index of Igata's documentation, which `AGENTS.md`
directs coding agents to use. It follows the
[Keep a Navigation Index](../practices/keep-a-navigation-index.md)
practice.

## Make Changes Visible

Each change to Igata begins with an open issue, and is made through a
pull request, as the
[Make Changes Visible](../practices/make-changes-visible.md) practice
asks. Two kinds of change need no issue: trivial corrections, such as a
typing error or a broken link, and releases. The ruleset that protects
main is described in [checks.md](checks.md#what-prevents-bypass).

## Growth

Igata grows from use. A project that adapts a practice records each
change and its reason in its statement of practices. An adaptation that
would serve other projects is proposed to Igata as an issue, and so is a
practice that several projects keep on their own. A practice is added or
revised when that experience shows that it is needed; until then, it
waits as an issue.
