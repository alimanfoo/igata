# Vocabulary

A project keeps one vocabulary, which defines its terms.

## Requirements

1. The project shall keep one vocabulary, which defines each term
   particular to the project.
2. Each concept shall have one term, and each term one concept. A
   field's established term shall be used where one exists.
3. Each definition shall be able to replace its term, and shall not be
   circular.
4. The vocabulary shall list deprecated terms, each with its
   replacement.
5. The project's code, documents and issues shall use the vocabulary's
   terms, and not its deprecated ones.
6. A change that introduces a term shall add it to the vocabulary.

An entry may refer to a definition elsewhere in the project, which is
then authoritative.

## Recommendations

1. Each term should have its own heading.
2. A definition taken from elsewhere should cite its source.
3. Deprecated terms should be listed last.

## Rationale

A coding agent uses whichever word is nearest. Without a vocabulary,
one thing gathers many names, and one name many meanings.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_.
- ISO 10241-1:2011, _Terminological entries in standards_.
- ASD-STE100, _Simplified Technical English_.
- Eric Evans, _Domain-Driven Design_, 2003: ubiquitous language.
