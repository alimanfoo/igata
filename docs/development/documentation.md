# Documentation guide

## Locations

User documentation is kept in `docs/`, outside `docs/development/`, and
developer documentation in `docs/development/`. Within the user
documentation, each practice is kept in `docs/practices/` and each
technique in `docs/techniques/`, apart from Igata's own documents, such
as its changelog. The entry points are kept at the root of the
repository: the README, which shows where each kind begins, and
`AGENTS.md`, which directs coding agents to the developer documentation.
`CLAUDE.md` imports `AGENTS.md`.

The documentation site is built from `docs/` and shows the latest
release. Its navigation, in `mkdocs.yml`, lists every document.
`uvx zensical serve` previews it.

The site is plain, as ink on paper. Its one colour, vermilion, marks
where the reader is.

## Maintained documents

Every document of Igata, the entry points included, is maintained.

## Accuracy

Each statement in Igata's documentation says what is true, and says all
that is meant and nothing more. This comes before every other quality of
a document: its register, and the simplicity that kanso asks for, serve
what it says and are never gained at its cost.

A change to a document's form alone, such as its wording, order or
layout, keeps what it means. When a change alters what a document means,
its description names that change of meaning, so that whoever reviews it
can see it.

Its image is 信達雅 _shin tatsu ga_, Yan Fu's three demands of a
translation: faithfulness, then clarity, then elegance, in that order.
Source: Yan Fu, preface to _Tianyanlun_, 1898.

## Register

All of Igata's documentation, user and developer alike, is written in
the voice of Brian Kernighan, as in _The C Programming Language_, but in
British English. Compare a draft with the introduction and Chapter 3 of
the book, which are in the
[publisher's sample](https://www.ciscopress.com/content/images/9780131103627/samplepages/0131103628.pdf).

Where an image from Japanese tradition guides a concept, it follows the
definition, briefly, with its source where it has one.

## Form of a practice

Each practice is one document of the user documentation, titled with the
practice's name, and its file is named to match. The name is an
imperative in title case, a verb and then what the practice concerns,
and is short enough to be said as a noun, as in "the Keep a Changelog
practice". The document opens by stating its scope: what the practice
concerns, without requirements. It then has four sections, in this
order:

1. Requirements: numbered, each an imperative. Permissions, with _may_,
   and exceptions follow the list.
2. Recommendations: numbered, each an imperative.
3. Rationale: the reasons for the practice's form.
4. Sources: the established standards and practices on which the
   practice draws, never a project that adopts Igata.

## Form of a technique

Each technique is one document of the user documentation, titled with
the technique's name. It opens by stating its scope: what the technique
concerns. It then has four sections, in this order:

1. Instructions: the technique itself, in imperatives addressed to
   whoever applies it, as prose or as numbered steps.
2. Application: who applies the technique, a person, a coding agent or
   both, and at which moments.
3. Rationale: the reasons for the technique's form.
4. Sources: as for a practice.
