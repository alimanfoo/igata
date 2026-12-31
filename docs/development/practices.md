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
for them. A coding agent may add or change a term only with a person's
agreement. This follows the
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

Before starting a change, make sure that an open issue says what is
needed and why. No issue is needed for a release, or to correct
something trivial, such as a typing error or a broken link. Make every
change through a pull request, opened as a draft as early as possible.
Link it to the issues that it addresses, and say which of them it
resolves. This follows the
[Make Changes Visible](../practices/make-changes-visible.md) practice.

## Use Issue Types and Templates

When filing an issue, choose its type from
[issue-types.md](issue-types.md), use the template for that type, and
give the issue the type's label. This follows the
[Use Issue Types and Templates](../practices/use-issue-types-and-templates.md)
practice.

## Define Pull Request Conventions

Follow the conventions in [pull-requests.md](pull-requests.md) for every
pull request, and write its description from the template. This follows
the
[Define Pull Request Conventions](../practices/define-pull-request-conventions.md)
practice.

## Keep a Pull Request Review Guide

When reviewing a pull request, follow
[pull-request-review.md](pull-request-review.md), which states what to
look for. This follows the
[Keep a Pull Request Review Guide](../practices/keep-a-pull-request-review-guide.md)
practice.

## Growth

Igata grows from use. A project that adapts a practice records each
change and its reason in its statement of practices. An adaptation that
would serve other projects is proposed to Igata as an issue, and so is a
practice that several projects keep on their own. A practice is added or
revised when that experience shows that it is needed; until then, it
waits as an issue.
