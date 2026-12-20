# Vocabulary

A project maintains a controlled vocabulary: one document that defines
the project's terms.

## Requirements

1. The project shall maintain one vocabulary.
2. The vocabulary shall have an entry for each term whose meaning is
   specific to the project, and for each term with which such a term
   could be confused.
3. Each concept shall be designated by one term, and each term shall
   designate one concept. Where a subject field has an established term
   for a concept, the vocabulary shall use that term.
4. Each definition shall state the broader concept and the
   characteristics that distinguish the concept from it, shall be
   substitutable for the term, and shall not be circular.
5. The vocabulary shall list the deprecated terms, each with the term to
   be used instead.
6. The project's code, documentation, instructions for coding agents and
   issues shall use the vocabulary's terms in the senses that it
   defines, and shall not use its deprecated terms in the senses that
   they are deprecated for.
7. The project's instructions for coding agents shall identify the
   vocabulary and require its use.
8. A change that introduces a term, or a new sense of a term, shall add
   it to the vocabulary in the same change.

An entry may refer to a definition in another of the project's
documents, which is then authoritative. A term that only one document
uses may be defined in that document alone.

## Recommendations

1. Each term should have its own heading, so that it can be referred to
   by a link.
2. The first sentence of an entry should be the definition, or a
   reference to it. Any further sentences should be notes.
3. Each definition should use only terms whose entries precede it.
4. A definition taken from another source should cite that source.
5. A term with two senses should have one entry, with the senses
   numbered.
6. The deprecated terms should be listed together at the end of the
   vocabulary.
7. A term's plural, verb forms and possessive should be treated as the
   term itself, with no other admitted terms.

## Rationale

A coding agent uses whichever word is at hand. Over the life of a
project, one concept acquires several terms and one term acquires
several meanings, and each reader, human or agent, interprets them
differently. A reviewer can identify an incorrect term only if the
correct one is recorded.

## Conformance

Conformance is determined by review of the vocabulary, the project's
instructions for coding agents, and the project's changes, against each
requirement. Conformance to requirement 6 can also be checked by
searching the project for each deprecated term.

## Sources

- ISO 704:2022, _Terminology work — Principles and methods_:
  requirements 3 and 4, and recommendation 3.
- ISO 10241-1:2011, _Terminological entries in standards — Part 1:
  General requirements and examples of presentation_: the parts of an
  entry, and the status of a term as preferred, admitted or deprecated.
- ISO 1087:2019, _Terminology work and terminology science —
  Vocabulary_: the terms of this practice.
- ASD-STE100, _Simplified Technical English_: requirement 5, and the
  search for deprecated terms.
- Eric Evans, _Domain-Driven Design_, Addison-Wesley, 2003: requirement
  6, a language that the code shares with the documentation.
- Scena's vocabulary, `docs/vocabulary.md` in alimanfoo/scena, where
  these requirements were first applied.
