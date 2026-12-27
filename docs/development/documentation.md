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

The site looks like ink on paper. Its one colour, vermilion, marks where
the reader is.

## Maintained documents

Every document of Igata, the entry points included, is maintained.

## Register

All of Igata's documentation, user and developer alike, is written in
the style of Brian Kernighan, as in _The C Programming Language_, but in
British English. The style exemplar is the introduction and Chapter 3 of
the book, which are in the
[publisher's sample](https://www.ciscopress.com/content/images/9780131103627/samplepages/0131103628.pdf).

Where an image from Japanese tradition guides a concept, it follows the
definition, briefly, with its source where it has one.

## Content refinement protocol

Once a passage has been drafted, settle its content in four passes, one
at a time and in this order:

1. **Generality.** Ask whether the draft dwells on one detail or one
   side of its subject, and misses a more general or more obvious point.
2. **Accuracy.** Ask whether each claim is true as stated, or is wrong,
   exaggerated or oversimplified.
3. **Redundancy.** Remove anything that its audience does not need,
   either because it is said elsewhere or because they would do nothing
   differently without it.
4. **Coherence.** Ask whether the passage agrees with itself and with
   the rest of the documentation. If another document is the one at
   fault, correct it too.

Then apply the style refinement protocol.

## Style refinement protocol

Once the content of a passage is settled, refine its style in four
passes, one at a time and in this order:

1. **Technical terms.** Use an established technical term where it makes
   the meaning clearer or more precise, without loss of generality.
2. **Style transfer.** Reread the style exemplar, then rewrite the
   passage in its style.
3. **Claudisms.** Find the habits of phrasing that are typical of a
   coding agent and that the style exemplar does not share, and rewrite
   each one in the style of the exemplar.
4. **Meaning.** Compare the passage with the draft, sentence by
   sentence, and restore any meaning that was lost or changed.

The comparison comes last because each of the other passes can change
the meaning.

## Form of a practice

Each practice is one document of the user documentation, titled with the
practice's name, and its file is named to match. The name is an
imperative in title case, a verb and then what the practice concerns,
and is short enough to be said as a noun, as in "the Keep a Changelog
practice". The document opens by defining its subject, and then states
its scope: what the practice concerns, without requirements. It then has
four sections, in this order:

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
