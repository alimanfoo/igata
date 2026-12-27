# Document Your Architecture

The architecture of a product is its structure: its components, and the
relationships between them. This practice concerns how a project
describes the architecture of its product.

## Requirements

1. Describe the product's components: where each one is located in the
   repository, what it is responsible for, and what it depends on.
2. Maintain the description.

## Recommendations

1. Keep the description in one document, at
   `docs/development/architecture.md`.
2. Describe the architecture at a level of abstraction that changes
   rarely, and leave implementation details to the code.
3. Where possible, add automated checks that enforce the architecture,
   such as a check on which components may depend on which.

## Sources

- ISO/IEC/IEEE 42010:2022: architecture description.
- arc42: the building block view.
- Simon Brown, the C4 model: levels of abstraction.
- Dewayne E. Perry and Alexander L. Wolf, "Foundations for the Study of
  Software Architecture", 1992: architectural erosion.
- Neal Ford, Rebecca Parsons and Patrick Kua, _Building Evolutionary
  Architectures_, 2017: architectural fitness functions.
