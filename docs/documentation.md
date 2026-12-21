# Documentation

A project keeps its user documentation apart from its developer
documentation, states where each is kept and the register in which it is
written, and keeps its maintained documents current.

## Requirements

1. Each document's location shall show whether it is user documentation
   or developer documentation.
2. The README shall show where each begins.
3. The developer documentation shall state, in one document, where each
   kind is kept, the register of each kind, and which documents are
   maintained.
4. Each document shall be written in the register of its kind.
5. A change shall update each maintained document that it affects, in
   the same change.
6. The maintained documents shall agree with the project's code and with
   one another.

The README and `AGENTS.md`, or its equivalent, are entry points, and may
be kept where their readers look for them. Requirement 1 does not apply
to them.

## Recommendations

1. User documentation should be kept in `docs/`, outside
   `docs/development/`, and developer documentation in
   `docs/development/`.
2. The locations, registers and maintained documents should be stated in
   `docs/development/documentation.md`, with the project's own
   conventions for its documentation.
3. A document that states requirements should use _shall_, _should_ and
   _may_.
4. A record should be dated, and should not be edited once it is made.

## Rationale

A reader, person or agent, knows at once whether a document is meant for
them, and how to read it, and can trust a maintained document to
describe the project as it is. A writer knows where a new document
belongs, and how to write it.

## Sources

- IEEE Std 1063-2001, _Software User Documentation_.
- ISO/IEC/IEEE 26514:2022, _Design and development of information for
  users_.
- ISO 9001:2015, clause 7.5: documented information, maintained and
  retained.
- ISO/IEC Directives, Part 2: the verbal forms.
- IETF BCP 14 (RFC 2119, RFC 8174): the same, in internet standards.
