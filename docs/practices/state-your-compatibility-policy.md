# State Your Compatibility Policy

A compatibility policy says what the users of a product can rely on from
one release to the next. It declares the product's public interface,
which might be the functions that a library exports, or the options and
output of a command-line tool. This practice concerns how a project
states its policy.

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

## Rationale

A compatibility policy tells users which features and properties of a
product they can rely on, and tells those who develop it which changes
would be breaking changes. Since it also says how the version number is
determined, users can tell from the number whether a release contains
breaking changes.

Without a policy, a coding agent may not be able to tell which features
and properties belong to the public interface. It may then make a
breaking change without noticing, for example by renaming an option that
users have put in their scripts, or it may preserve implementation
details for backward compatibility that nobody needs.

## Sources

- Semantic Versioning 2.0.0: the declared public API.
- PEP 387, _Backwards Compatibility Policy_.
- Titus Winters, Tom Manshreck and Hyrum Wright, _Software Engineering
  at Google_, 2020: Hyrum's Law.
