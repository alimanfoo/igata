# State Your Compatibility Policy

A compatibility policy says what the users of a product can rely on from
one release to the next. This practice concerns how a project states its
policy.

## Requirements

1. Maintain one document that declares the product's public interface:
   the features and properties that its users can rely on.
2. In the document, state which changes to the public interface are
   breaking changes, and how the changes in a release determine its
   version number.

## Recommendations

1. Keep the document at `docs/compatibility.md`.
2. In the document, state any notable exclusions from the public
   interface, such as the wording of messages.

## Sources

- Semantic Versioning 2.0.0: the declared public API.
- PEP 387, _Backwards Compatibility Policy_.
- Titus Winters, Tom Manshreck and Hyrum Wright, _Software Engineering
  at Google_, 2020: Hyrum's Law.
