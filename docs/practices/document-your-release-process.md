# Document Your Release Process

This practice concerns how a project makes a release of its product.

## Requirements

1. State, in one document, how a release is made.
2. Give each release a version number, and a tag in the repository that
   names it.
3. When the project keeps a changelog, complete its record of the
   changes that the release includes, then put them under the release's
   version and date.
4. When the project states a compatibility policy, choose each release's
   version number according to it.

## Recommendations

1. Keep the document at `docs/development/release.md`.
2. Use Semantic Versioning.

## Rationale

A release is rare enough that its steps are forgotten between releases,
and consequential enough that a missed step reaches every user. A coding
agent asked to make a release does what releases usually involve, not
what this project's involve. A version number identifies the release to
those who use the product, and to the projects that follow it.

## Sources

- Semantic Versioning 2.0.0.
- ISO/IEC/IEEE 12207:2017: configuration management.
- Keep a Changelog 1.1.0.
