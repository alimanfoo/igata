# Vocabulary

A coding agent may add or change a term only with a person's agreement.

Requirement, recommendation and permission have their meanings in the
ISO/IEC Directives, Part 2.

The types of issue are defined in [issue-types.md](issue-types.md).

## coding agent

A language model and the agent harness that runs it, which together
carry out a project's work, such as Claude Code or Codex.

## session

One run of a coding agent, from its start to its end, with the context
that it holds.

## independent coding agent

A coding agent that reviews a change without the context of the session
that made it. It may be a subagent of that session.

## agent boot sequence

The steps that a coding agent takes before it answers anyone or does any
work, at the start of each session and again after its context is
compacted. Its image is 段取り _dandori_, the setting-up before
work: 段取り八分, preparation is eight tenths of the work.

## product

A thing made for use, such as a piece of software or a set of practices.

## behaviour

What a product does, as its users see it.

## architecture

The structure of a product: its components, and the relationships
between them.

## defect

An imperfection or deficiency in a product, by which it fails to meet
its specification. Source: the PMBOK Guide, defect.

## project

The development of a product by coding agents, together with the
product's repository.

## change

A modification of a project's repository, reviewed and merged as one
unit, such as a pull request.

## check

An automated verification of a change, which passes or fails.

## test

An execution of a product, or of one of its components, under specified
conditions, to evaluate whether it behaves as expected. Source:
ISO/IEC/IEEE 24765, test.

## audit

An examination of a whole project against stated criteria, which
produces findings.

## audit programme

The set of audits that a project conducts.

## quality metric

A quantitative measure of the degree to which a product possesses a
given quality attribute. Source: ISO/IEC/IEEE 24765, quality metric.

## quality standard

The document that defines a product's quality metrics, and the target
for each.

## maintenance schedule

The document that lists a project's routine maintenance, and when each
task is done.

## purpose

The problem that a project addresses, and what it aims to achieve. Its
image is 方針 _hōshin_, the compass needle: it gives the direction, not
the route.

## user documentation

Documentation for those who use a project's product. Source: IEEE Std
1063-2001, _Software User Documentation_.

## developer documentation

Documentation for those who develop a project's product.

## documentation guide

The document that guides those who write a project's documentation.

## coding style guide

The document that states a project's conventions for writing code.

## vocabulary

The document that defines the concepts of a project's domain and the
terms for them.

## entry point

A document that a reader opens first, and that directs them to the
documentation.

## maintained document

A document that describes a project as it is, and changes with it for as
long as the project lasts. Source: ISO 9001:2015, clause 7.5, maintained
documented information.

## register

The variety of language in which a document is written.

## practice

A protocol for working together on a project, anchored in its
repository. Its image is 式目 _shikimoku_, the written rules by which
several poets compose one poem. Source: Nijō Yoshimoto, _Ōan
shinshiki_, 1372.

## technique

A short pattern of action, chosen and applied by whoever does a
project's work, at the moment it serves. Its image is 技 _waza_, such as
a throw in judo, made when the opening comes.

## principle

A position, found in good work rather than imposed on it, from which a
project's choices are reasoned. Its image is 理 _ri_, the grain of jade,
along which the stone is worked.

## adopt

To keep a practice's form as stated. Its image is 守 _shu_, the first
stage of 守破離 _shuhari_.

## adapt

To break a practice's form where the project requires, stating each
change and its reason. Its image is 破 _ha_, the second stage.

## reference

A published body of practices, such as Igata or a standard, from which a
project takes a practice.

## release

A version of a project's product that is made available to its users.
Source: ISO/IEC/IEEE 12207:2017, release.

## public interface

The features and properties of a product that the project declares its
users can rely on. Source: Semantic Versioning 2.0.0, public API.

## navigation index

An index of a project's code and documentation, which coding agents use
to find what is relevant to a task.

## changelog

The document that records, for each release, each change that a
project's users would notice.

## statement of practices

The document that lists the practices that a project follows, and how it
follows each.

## Deprecated terms

- "goal" and "problem statement": [purpose](#purpose).
- "discipline": [technique](#technique).
