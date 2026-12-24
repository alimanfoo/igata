# Document Your Architecture

This practice concerns the architecture of a project's product: its
components, and the relationships between them.

## Requirements

1. Describe, in one document, the product's components, where each is
   located in the repository, what it is responsible for, and what it
   depends on.
2. Maintain the document.

## Recommendations

1. Keep the document at `docs/development/architecture.md`.
2. Describe the architecture at a level of abstraction that changes
   rarely, and leave implementation details to the code.
3. Where possible, add automated checks that enforce the architecture,
   such as the permitted dependencies between components.

## Rationale

A coding agent reads the code that its task touches, and infers the
rest. It places code wherever it happens to be working, rather than in
the component responsible, and adds whatever dependency is convenient.
The code shows which dependencies exist, not which are intended, so each
such change looks plausible, and together they erode the architecture.
The document states the intended structure, and automated checks can
enforce it on every change.

## Sources

- ISO/IEC/IEEE 42010:2022: architecture description.
- arc42: the building block view.
- Simon Brown, the C4 model: levels of abstraction.
- Dewayne E. Perry and Alexander L. Wolf, "Foundations for the Study of
  Software Architecture", 1992: architectural erosion.
- Neal Ford, Rebecca Parsons and Patrick Kua, _Building Evolutionary
  Architectures_, 2017: architectural fitness functions.
