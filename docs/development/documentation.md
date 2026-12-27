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

## Writing protocol

Follow this protocol to write or rewrite a passage. A coding agent says
what each pass is before making it.

First, write the content as a list of points, not prose. Take the list
through these passes, one at a time and in this order:

1. **Need.** Ask what the reader needs to know. Add what is missing, and
   cut the rest. The reader of a practice is someone adopting it.
2. **Generality.** Ask whether the list dwells on one detail or one side
   of its subject, and misses a more general or more obvious point.
3. **Accuracy.** Ask whether each point is true as stated, or is wrong,
   exaggerated or oversimplified.
4. **Coherence.** Ask whether the list agrees with itself and with the
   rest of the documentation. If another document is the one at fault,
   correct it too.
5. **Terminology.** Use an established technical term where it makes a
   point clearer or more precise, without loss of generality.

The person and the coding agent then look at the list together, and
agree it.

Next, write the prose from the agreed list, in two passes:

1. **Style.** Reread the style exemplar, then write the passage in the
   style of the exemplar.
2. **Claudisms.** Find the habits of phrasing that are typical of a
   coding agent, and rewrite each one in the style of the exemplar.

The person then reviews the prose.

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
