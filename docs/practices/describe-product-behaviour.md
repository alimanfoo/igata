# Describe Product Behaviour

A product's behaviour is what it does, as its users see it. This
practice concerns how a project describes the behaviour that it intends.

## Requirements

1. Describe the product's intended behaviour from the point of view of
   its users.
2. Maintain the description.
3. Treat behaviour of the product that contradicts the description as a
   defect.

## Recommendations

1. Keep the description in one document, at
   `docs/development/behaviour.md`.
2. Describe each behaviour as a story or a use case: what users do and
   see, in the order it happens, and what they have at the end. Leave
   out implementation details.
3. Besides normal use, describe the user errors and external faults that
   are expected, and how the product handles each.
4. Give each behaviour its own heading, so that an issue or a change can
   cite it.

## Sources

- Ivar Jacobson, _Object-Oriented Software Engineering: A Use Case
  Driven Approach_, 1992.
- Alistair Cockburn, _Writing Effective Use Cases_, 2001.
- Mike Cohn, _User Stories Applied_, 2004.
- Dan North, "Introducing BDD", 2006.
- ISO/IEC/IEEE 29148:2018: operational scenarios.
