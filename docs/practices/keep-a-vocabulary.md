# Keep a Vocabulary

A vocabulary is a document that defines the concepts of a project's
domain, and the terms for them. This practice concerns how a project
keeps and uses one.

## Requirements

1. Keep one vocabulary that defines each concept particular to the
   project, including any that the project names with a common word.
2. Give each concept one term, and do not use that term for any other
   concept. If a concept is already established in its field, use the
   field's established term for it.
3. Write each definition so that it can replace its term in a sentence,
   and is not circular.
4. List deprecated terms in the vocabulary, each with the term that
   replaces it.
5. Use the vocabulary's terms in the project's code, documents and
   issues, and not the deprecated ones.

The vocabulary may also state how its concepts are related, and any
rules that apply to them.

An entry may refer to a definition elsewhere in the project, which is
then authoritative. The vocabulary may also refer to a document that
defines some of the project's concepts, if the document marks each term
where it is defined. The document's definitions are then authoritative,
and its terms do not need entries of their own.

## Recommendations

1. Keep the vocabulary at `docs/development/vocabulary.md`.
2. Give each term its own heading.
3. If a definition is taken from elsewhere, cite its source.
4. List deprecated terms last.

## Rationale

A project has concepts of its own, and names many of them with common
words. In one project, for example, a session might be one run of a
coding agent, rather than a user's login session. A coding agent takes
such a word in its common sense, because it shares none of the project's
understanding of the word except what is written. The vocabulary writes
that understanding down. It is the written part of the project's 場
_ba_.

If a project has no vocabulary, its people and coding agents come to use
several names for one concept, and the same name for different concepts.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_.
- ISO 10241-1:2011, _Terminological entries in standards_.
- ASD-STE100, _Simplified Technical English_.
- OMG, _Semantics of Business Vocabulary and Business Rules_ (SBVR),
  version 1.5, 2019.
- Eric Evans, _Domain-Driven Design_, 2003: ubiquitous language.
- Ikujirō Nonaka and Noboru Konno, "The Concept of 'Ba'", _California
  Management Review_, 1998.
