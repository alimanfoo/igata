# Keep a Vocabulary

A vocabulary lists the terms that a project uses for the concepts of its
domain, and defines each one. This practice concerns how a project keeps
a vocabulary and uses it.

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
5. Use the vocabulary's terms, and not the deprecated ones, in the
   project's code, documents and issues.

The vocabulary may also state the relations between its concepts, and
any rules that apply to them.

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

A common vocabulary lets people and coding agents communicate accurately
about a project. Many of a project's concepts are named with common
words. In a project about coding agents, for example, a session might be
one run of an agent, whereas in a web application it is usually the time
for which a user is logged in. If there is not enough context to
disambiguate the word, an agent may take it in its common sense.

Each concept needs a single term, because a reader who finds two terms
in a document may suppose that they mean different things. Similarly, if
one term is used for two concepts, the reader may confuse them.
Deprecated terms are listed because they may still turn up in older code
and issues, where a reader needs to know which term has replaced them.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_.
- ISO 10241-1:2011, _Terminological entries in standards_.
- ASD-STE100, _Simplified Technical English_.
- OMG, _Semantics of Business Vocabulary and Business Rules_ (SBVR),
  version 1.5, 2019.
- Eric Evans, _Domain-Driven Design_, 2003: ubiquitous language.
