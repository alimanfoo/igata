# State Your Compatibility Policy

A compatibility policy describes the features and properties of a
product that its users can rely on from one release to the next.
Together these are called the public interface. In a library, the public
interface might consist of the functions that other programs may call;
in a command-line tool, it might be the options and the format of the
output. This practice concerns how a project states its policy.

## Requirements

1. Write down the product's public interface, that is, the features and
   properties that its users can rely on. Keep it in a single document,
   and maintain that document.
2. In the same document, define which changes to the public interface
   count as breaking changes, and explain how the version number of a
   release is determined by the changes that it contains.

## Recommendations

1. Put the document in `docs/compatibility.md`.
2. In the document, list anything notable that is not part of the public
   interface, such as the wording of messages.

## Rationale

Users who know what the public interface is can build on it with some
confidence. The policy is also useful to those who develop the product,
because it tells them which of their changes would be breaking changes.
Since the version number of a release follows from the changes in it,
users can look at the number to see whether the release contains a
breaking change.

It can be hard to tell from the code alone what the public interface is,
and a coding agent that has no policy to consult may guess wrongly. It
might rename an option because the new name is clearer, without noticing
that this is a breaking change for every script that uses the old one.
On the other hand, it might keep an internal function for the sake of
backward compatibility, although nobody needs it.

## Sources

- Semantic Versioning 2.0.0: the declared public API.
- PEP 387, _Backwards Compatibility Policy_.
- Titus Winters, Tom Manshreck and Hyrum Wright, _Software Engineering
  at Google_, 2020: Hyrum's Law.
