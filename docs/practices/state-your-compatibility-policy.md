# State Your Compatibility Policy

This practice concerns what the users of a project's product can rely on
from one release to the next.

## Requirements

1. Maintain one document, which defines the product's public interface:
   the features and properties that the project commits to keep backward
   compatible.
2. In the document, state which changes to the public interface are
   breaking changes, and how the changes in a release determine its
   version number.

## Recommendations

1. Keep the document at `docs/compatibility.md`.
2. In the document, state what is not part of the public interface,
   where a user might assume that it is.

## Rationale

A coding agent sees what a product does, but not what the project has
committed to keep compatible. It may make a breaking change without
noticing, or preserve implementation details for backward compatibility
that nobody needs. The document tells it which changes are breaking, and
tells users what they can rely on and what a version number means.

## Sources

- Semantic Versioning 2.0.0: the declared public API.
- PEP 387, _Backwards Compatibility Policy_.
- Titus Winters, Tom Manshreck and Hyrum Wright, _Software Engineering
  at Google_, 2020: Hyrum's Law.
