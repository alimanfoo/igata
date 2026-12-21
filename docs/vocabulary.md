# Vocabulary

This practice concerns the concepts of a project's domain, and the terms
for them.

## Requirements

1. The project shall keep one vocabulary, which defines each concept
   particular to the project, including each that it names with a common
   word.
2. Each concept shall have one term, and each term one concept. An
   established concept shall have its field's established term.
3. Each definition shall be able to replace its term, and shall not be
   circular.
4. The vocabulary shall list deprecated terms, each with its
   replacement.
5. The project's code, documents and issues shall use the vocabulary's
   terms, and not its deprecated ones.
6. A change that introduces a concept or a term, or changes a meaning,
   shall amend the vocabulary.

The vocabulary may state the relations between its concepts and the
rules that hold of them. An entry may refer to a definition elsewhere in
the project, which is then authoritative.

## Recommendations

1. The vocabulary should be kept at `docs/development/vocabulary.md`.
2. Each term should have its own heading.
3. A definition taken from elsewhere should cite its source.
4. Deprecated terms should be listed last.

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
