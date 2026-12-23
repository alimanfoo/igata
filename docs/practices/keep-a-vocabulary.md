# Keep a Vocabulary

This practice concerns the concepts of a project's domain, and the terms
for them.

## Requirements

1. Keep one vocabulary, which defines each concept particular to the
   project, including each that it names with a common word.
2. Give each concept one term, and each term one concept. Give an
   established concept its field's established term.
3. Write each definition so that it can replace its term, and is not
   circular.
4. List deprecated terms in the vocabulary, each with its replacement.
5. Use the vocabulary's terms in the project's code, documents and
   issues, and not its deprecated ones.

The vocabulary may state the relations between its concepts and the
rules that hold of them. An entry may refer to a definition elsewhere in
the project, which is then authoritative. The vocabulary may also refer
as a whole to a document that defines some of the project's concepts, if
that document marks each term where it defines it. The document's
definitions are then authoritative, and its terms need no entries of
their own.

## Recommendations

1. Keep the vocabulary at `docs/development/vocabulary.md`.
2. Give each term its own heading.
3. Cite the source of a definition taken from elsewhere.
4. List deprecated terms last.

## Rationale

A project forms concepts of its own, and names many of them with common
words. A coding agent reads each word in its common meaning, and has no
shared understanding to correct it except what is written. The
vocabulary writes that understanding down: it is the written part of the
project's 場 _ba_. Without a vocabulary, one thing gathers many names,
and one name many meanings.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_.
- ISO 10241-1:2011, _Terminological entries in standards_.
- ASD-STE100, _Simplified Technical English_.
- OMG, _Semantics of Business Vocabulary and Business Rules_ (SBVR),
  version 1.5, 2019.
- Eric Evans, _Domain-Driven Design_, 2003: ubiquitous language.
- Ikujirō Nonaka and Noboru Konno, "The Concept of 'Ba'", _California
  Management Review_, 1998.
