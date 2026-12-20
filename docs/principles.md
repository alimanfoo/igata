# Principles

A project states its principles: the preferences that guide its
development choices where no practice decides them.

## Requirements

1. The project shall state its principles in one document.
2. Each principle shall state a preference between two things of value,
   naming the one preferred and the one given up.
3. Each principle shall state its rationale, and how it guides a
   development choice.
4. A change that departs from a principle shall say so, with the
   reason.
5. A principle shall not restate a requirement of a practice.

## Recommendations

1. The principles should be few enough to be kept in mind while
   working.
2. Each principle should be stated in the form _X over Y_.
3. A principle should give an example of a choice that it decides.
4. The principles should be kept at `docs/development/principles.md`.

## Rationale

A coding agent makes many choices that no practice decides, and in
their absence it applies a general taste that is not the project's. A
principle that names what it gives up can decide such a choice. A
principle that gives up nothing, such as a commitment to quality,
cannot, since no choice is against it. A departure from a principle,
recorded with its reason, keeps the principle honest: either the
departure was justified, or the principle needs revision.

## Conformance

Conformance is determined by review of the principles against
requirements 2, 3 and 5, and of each change against requirement 4.

## Sources

- The TOGAF Standard, The Open Group: architecture principles, each
  stated with its rationale and its implications.
- The Manifesto for Agile Software Development, 2001: values stated as
  preferences of one thing over another, each of which has value.
- Tim Peters, PEP 20, _The Zen of Python_: a project's principles,
  stated briefly and as preferences.
- M. D. McIlroy, E. N. Pinson and B. A. Tague, "Unix Time-Sharing
  System: Foreword", _The Bell System Technical Journal_, 1978: the Unix
  philosophy, a small set of maxims that guide design.
