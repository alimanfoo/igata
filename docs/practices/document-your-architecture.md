# Document Your Architecture

The architecture of a product is its structure, that is, the components
from which it is built and the relationships between them. The
components might be modules, libraries or services; one of them might
call another, for instance, or store data that another reads. This
practice concerns how a project documents the architecture of its
product.

## Requirements

1. Write a description of the components that make up the product. For
   each one, say where it is in the repository, what it is responsible
   for, and what it depends on.
2. Maintain the description as the product changes.

## Recommendations

1. Put the whole description in one document,
   `docs/development/architecture.md`.
2. Choose a level of abstraction at which the description will seldom
   have to change. Implementation details are better left to the code.
3. If the architecture can be enforced by automated checks, add them.
   For example, a check might reject a change that makes one component
   depend on another when it is not permitted to.

## Sources

- ISO/IEC/IEEE 42010:2022: architecture description.
- arc42: the building block view.
- Simon Brown, the C4 model: levels of abstraction.
- Dewayne E. Perry and Alexander L. Wolf, "Foundations for the Study of
  Software Architecture", 1992: architectural erosion.
- Neal Ford, Rebecca Parsons and Patrick Kua, _Building Evolutionary
  Architectures_, 2017: architectural fitness functions.
