# Documentation

A project keeps its user documentation apart from its developer
documentation, and writes each in a stated register.

## Requirements

1. Each document's location shall show whether it is user documentation
   or developer documentation.
2. The README shall show where each begins.
3. The developer documentation shall state the register of each kind,
   and each document shall be written in the register of its kind.

`AGENTS.md`, or its equivalent, is developer documentation, and may be
kept where it is read from. Requirement 1 does not apply to the README.

## Recommendations

1. User documentation should be kept in `docs/`, and developer
   documentation in `docs/development/`.
2. A document that states requirements should use _shall_, _should_ and
   _may_.

## Rationale

A reader, person or agent, knows at once whether a document is meant
for them, and how to read it.

## Sources

- IEEE Std 1063-2001, _Software User Documentation_.
- ISO/IEC/IEEE 26514:2022, _Design and development of information for
  users_.
- ISO/IEC Directives, Part 2: the verbal forms.
- IETF BCP 14 (RFC 2119, RFC 8174): the same, in internet standards.
