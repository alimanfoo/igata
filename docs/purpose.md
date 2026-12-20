# Purpose

A project states its purpose: the problem that it addresses, and what
it is to achieve. The purpose is the reference against which the
project's development choices are judged.

## Requirements

1. The project shall state its purpose in one document, which is
   authoritative.
2. The purpose shall state the problem that the project addresses, and
   what the project is to achieve.
3. A change shall not conflict with the purpose. A change that would
   conflict with it shall revise the purpose first, and say so.
4. Any other document that communicates the purpose shall agree with
   the authoritative statement.

Other documents, such as the README or the product documentation, may
communicate the purpose to their readers.

## Recommendations

1. The purpose should state who has the problem, and what they lack.
2. The purpose should not prescribe a solution, so that it can decide
   between alternative solutions.
3. The purpose should be brief enough to be read before every piece of
   work.
4. The authoritative statement should be kept at
   `docs/development/purpose.md`.
5. A document that communicates the purpose should link to the
   authoritative statement.

## Rationale

A coding agent judges a choice against the request at hand, and a
request seen alone does not say which of several plausible choices
serves the project. A stated purpose gives every choice the same
reference, and makes a choice that departs from it visible. Revising the
purpose explicitly, rather than drifting from it, keeps the reference
true.

## Conformance

Conformance is determined by review of the purpose against requirement
2, of each change against requirement 3, and of each document that
communicates the purpose against requirement 4.

## Sources

- ISO/IEC/IEEE 29148:2018, _Systems and software engineering — Life
  cycle processes — Requirements engineering_: the business purpose and
  problem that a business requirements specification begins from.
- _A Guide to the Project Management Body of Knowledge_ (PMBOK Guide),
  Project Management Institute: the purpose stated in a project charter.
- Hoshin kanri, the policy deployment practice of Lean management: each
  decision aligned with a stated direction, its true north.
