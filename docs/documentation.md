# Documentation

This practice concerns how a project's documentation is organised,
written and kept.

## Requirements

1. Each document shall be user documentation or developer documentation,
   and its location shall show which.
2. Each kind of documentation shall have one register, in which each of
   its documents shall be written.
3. A change that makes a maintained document inaccurate or incomplete
   shall correct it, in the same change.
4. The developer documentation shall state, in one document, where each
   kind is kept, the register of each kind, and which documents are
   maintained.

The README and `AGENTS.md`, or its equivalent, are entry points, and may
be kept where their readers look for them. Requirements 1 and 2 do not
apply to them.

## Recommendations

1. User documentation should be kept in `docs/`, outside
   `docs/development/`, and developer documentation in
   `docs/development/`.
2. A document that states requirements should use _shall_, _should_ and
   _may_.
3. The document of requirement 4 should be kept at
   `docs/development/documentation.md`, with the project's own
   conventions for its documentation.
4. The README should link to the beginning of each kind.
5. `AGENTS.md`, or its equivalent, should direct coding agents to read
   the developer documentation in full before they start work.

## Rationale

A reader, person or agent, knows at once whether a document is meant for
them and how to read it, and can trust a maintained document to describe
the project as it is. A writer knows where a new document belongs, how
to write it, and what a change must correct.

## Sources

- IEEE Std 1063-2001, _Software User Documentation_.
- ISO/IEC/IEEE 26514:2022, _Design and development of information for
  users_.
- ISO 9001:2015, clause 7.5: maintained documented information.
- ISO/IEC Directives, Part 2: the verbal forms.
- IETF BCP 14 (RFC 2119, RFC 8174): the same, in internet standards.
