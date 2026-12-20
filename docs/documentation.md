# Documentation

A project separates its user documentation from its developer
documentation, and specifies the register in which each is written.

## Requirements

1. Each of the project's documents shall be identifiable, from its
   location, as user documentation or developer documentation.
2. A documentation site, if the project has one, shall separate the two
   in its navigation.
3. The project's developer documentation shall specify the register
   of its user documentation and of its developer documentation.
4. Each document shall be written in the register specified for its
   kind.

A file that the program running a coding agent reads from a fixed
location, such as `AGENTS.md`, may be kept in that location, and is
developer documentation. The repository's README may name the product
and link to the entry points of the user documentation and of the
developer documentation, and is then of neither kind.

## Recommendations

1. User documentation should be kept in `docs/`, with its entry point at
   `docs/index.md`, developer documentation should be kept in
   `docs/development/`, and the repository's README should name the
   product and link to both entry points.
2. A document that states requirements should use the verbal forms of
   the ISO/IEC Directives, Part 2: _shall_ for a requirement, _should_
   for a recommendation, _may_ for a permission and _can_ for a
   possibility.
3. Developer documentation should be written in a precise, accurate
   and impersonal technical register.

## Rationale

A reader, human or agent, can determine from a document's location
whether it is for those who use the product or those who develop it, and
therefore whether it is relevant. A coding agent writes in whichever
register its context suggests, and the register of one document
carries into the next. A register that is specified is one that a
document can be reviewed against, and the verbal forms of a
requirements document let a reader distinguish a requirement from a
recommendation, a permission or a possibility.

## Conformance

Conformance is determined by review of the location of each document,
of the documentation site's navigation, and of each document's register,
against each requirement.

## Sources

- IEEE Std 1063-2001, _IEEE Standard for Software User Documentation_:
  the term user documentation.
- ISO/IEC/IEEE 15289:2019, _Systems and software engineering — Content
  of life-cycle information items (documentation)_: information for
  users as a kind of information item distinct from the descriptions of
  a system's design and development.
- ISO/IEC/IEEE 26514:2022, _Systems and software engineering — Design
  and development of information for users_: information for users as a
  body of documentation in its own right.
- The Python Developer's Guide, kept apart from the Python
  documentation, and the `CONTRIBUTING` file that GitHub recognizes:
  established practice of documenting a project's development apart from
  its use.
- ISO/IEC Directives, Part 2, _Principles and rules for the structure
  and drafting of ISO and IEC documents_: the verbal forms of
  recommendation 2.
- IETF BCP 14 (RFC 2119 and RFC 8174), _Key words for use in RFCs to
  Indicate Requirement Levels_: the same distinction, as practised in
  internet standards.
- ASD-STE100, _Simplified Technical English_: a register specified for
  a kind of documentation, and documents reviewed against it.
- The Google developer documentation style guide and the Microsoft
  Writing Style Guide: the register of documentation specified, as
  established practice in software.
