# Document Your Architecture

The architecture of a product is its structure: the components from
which it is built, and the relationships between them. A component might
be a module, a library or a service. This practice concerns how a
project describes the architecture of its product.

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

## Rationale

A description of the architecture tells people and coding agents what
the intended architecture is, and so helps them to decide where a change
belongs. The code shows only the implemented architecture, which may
already differ from the intended one.

A coding agent may read only the code that its task touches, and then
put new code in a component that is not responsible for it, or add a
dependency that was not intended. For example, an agent that is asked to
show a customer's balance on a web page might query the database from
the page itself, although another component is responsible for all
database access. Since the page works, and the code does not show what
was intended, this kind of mistake can be hard to find. When many such
changes are made, the result can be architectural erosion, in which the
implemented architecture gradually departs from the intended one. A
reviewer who has the description can compare each change with it.

## Sources

- ISO/IEC/IEEE 42010:2022: architecture description.
- arc42: the building block view.
- Simon Brown, the C4 model: levels of abstraction.
- Dewayne E. Perry and Alexander L. Wolf, "Foundations for the Study of
  Software Architecture", 1992: architectural erosion.
- Neal Ford, Rebecca Parsons and Patrick Kua, _Building Evolutionary
  Architectures_, 2017: architectural fitness functions.
