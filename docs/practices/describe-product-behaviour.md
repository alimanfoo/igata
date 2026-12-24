# Describe Product Behaviour

This practice concerns the behaviour that a project intends its product
to have, as its users see it.

## Requirements

1. Describe, in one document, the behaviour that the project intends its
   product to have, from the point of view of its users.
2. Maintain the document.
3. Treat behaviour of the product that contradicts the document as a
   defect.

Behaviour that the document does not describe may change without notice,
unless it is part of the public interface that the project's
compatibility policy defines.

## Recommendations

1. Keep the document at `docs/development/behaviour.md`.
2. Describe each behaviour as a story or a use case: what users do and
   see, in the order it happens, and what they have at the end. Leave
   out implementation details.
3. Besides normal use, describe the user errors and external faults that
   are expected, and how the product handles each.
4. Give each behaviour its own heading, so that an issue or a change can
   cite it.

## Rationale

A coding agent sees what a product does, not what it is meant to do, and
cannot tell an intended behaviour from an accident of the code. The
document tells it what is meant, and a story tells it in the form that
people and agents both read most easily. Told which errors and faults
are expected, it handles those, and does not guard against every failure
it can imagine.

## Sources

- Ivar Jacobson, _Object-Oriented Software Engineering: A Use Case
  Driven Approach_, 1992.
- Alistair Cockburn, _Writing Effective Use Cases_, 2001.
- Mike Cohn, _User Stories Applied_, 2004.
- Dan North, "Introducing BDD", 2006.
- ISO/IEC/IEEE 29148:2018: operational scenarios.
