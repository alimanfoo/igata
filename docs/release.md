# Release

This practice concerns how a project makes a release of its product.

## Requirements

1. The project shall state, in one document, how a release is made.
2. Each release shall have a version, and shall be identified in the
   repository by a tag that names its version.

## Recommendations

1. The document should be kept at `docs/development/release.md`.
2. Versions should follow Semantic Versioning.

## Rationale

A release is rare enough that its steps are forgotten between releases,
and consequential enough that a missed step reaches every user. A coding
agent asked to make a release does what releases usually involve, not
what this project's involve. A version lets those who use the product,
and the projects that follow it, say which release they mean.

## Sources

- Semantic Versioning 2.0.0.
- ISO/IEC/IEEE 12207:2017: configuration management.
