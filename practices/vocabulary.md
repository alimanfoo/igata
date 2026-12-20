# Vocabulary

A project keeps one vocabulary: a document that says what the project's
words mean. Its code, its documents, its agents' instructions and its
issues use those words in those senses, and no others.

## What it asks

- **Scope.** The vocabulary has an entry for each term whose meaning is
  particular to the project, and for each term that one of the
  project's could be mistaken for.
- **One term, one concept.** Each concept has one term, and each term
  names one concept. Where a field has an established term, the
  vocabulary uses it.
- **One entry for each term**, under its own heading, so that anything
  can link to it. The entry's first sentence defines the term, or links
  to its definition in another of the project's documents, which is then
  authoritative. Any later sentences are notes.
- **Definitions.** A definition says what kind of thing the term names
  and what distinguishes it, can replace the term in a sentence, uses
  only terms whose entries come before it, and names its source when it
  is taken from elsewhere.
- **Two senses.** A word with two senses has one entry, which numbers
  them.
- **Deprecated terms.** The vocabulary ends with the words that are not
  to be used for a concept, each with the term to use instead.
- **Local terms.** A term that only one file uses may be defined in
  that file alone.
- **Change.** A change that needs a new term, or a new meaning for one,
  updates the vocabulary in the same change.

## Reason

A coding agent picks up whatever word is nearest. Over a project's life
one thing gains several names, and one word gains several meanings, and
each reader, person or agent, takes them differently. A reviewer can
find the wrong word only when the right one is written down.

## How to tell

- The project's instructions for agents name the vocabulary, and tell
  every session to read it and to use its words.
- The project's standard measures the things named by more than one
  term, and the uses of deprecated terms, against the vocabulary.
- Every change that introduces a term adds it to the vocabulary, or
  says where it is already defined.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_: one term
  for each concept, and definitions that give a broader kind and what
  distinguishes the term, that can replace the term, that are not
  circular, and that use only terms defined before them.
- ISO 10241-1:2011, _Terminological entries in standards — Part 1:
  General requirements and examples of presentation_: an entry's
  definition, notes and source, and a term's status as preferred or
  deprecated.
- ISO 1087:2019, _Terminology work and terminology science —
  Vocabulary_: the terms for this practice itself.
- ASD-STE100, _Simplified Technical English_: one meaning for each word,
  and the words not to use, each with the word to use instead.
- Eric Evans, _Domain-Driven Design_, Addison-Wesley, 2003: a ubiquitous
  language that the code shares with the documents and the
  conversations about them.
- Scena's vocabulary, `docs/vocabulary.md` in alimanfoo/scena, where
  these rules were first worked out.
