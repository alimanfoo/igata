# Product and development documentation

A project separates the documentation of its product from the
documentation of its development.

## Requirements

1. Each of the project's documents shall be identifiable, from its
   location, as product documentation or development documentation.
2. A documentation site, if the project has one, shall separate the two
   in its navigation.

## Recommendations

1. Product documentation should be kept in `docs/`, development
   documentation in `docs/development/`, and the repository's README
   should state what the product is and link to both.

## Rationale

A reader, human or agent, can determine from a document's location
whether it concerns the use of the product or its development, and
therefore whether it is relevant.

## Conformance

Conformance is determined by review of the location of each document,
and of the documentation site's navigation, against each requirement.

## Sources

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
