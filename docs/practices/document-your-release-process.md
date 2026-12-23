# Document Your Release Process

This practice concerns how a project makes a release of its product.

## Requirements

1. State, in one document, how a release is made.
2. Give each release a version, and mark it in the repository with a tag
   that names its version.
3. When the project keeps a changelog, complete its record of the
   changes that the release includes, then put them under the release's
   version and date.

## Recommendations

1. Keep the document at `docs/development/release.md`.
2. Use Semantic Versioning.

## Rationale

A release is rare enough that its steps are forgotten between releases,
and consequential enough that a missed step reaches every user. A coding
agent asked to make a release does what releases usually involve, not
what this project's involve. A version lets those who use the product,
and the projects that follow it, say which release they mean.

## Sources

- Semantic Versioning 2.0.0.
- ISO/IEC/IEEE 12207:2017: configuration management.
- Keep a Changelog 1.1.0.
