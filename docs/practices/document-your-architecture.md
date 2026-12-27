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

## Rationale

A person or a coding agent who is about to change a product has to
decide where the change belongs, and this is easier if the intended
architecture has been written down. The code shows only the architecture
as it was implemented, which may already differ from the intended one.

A coding agent may look at no more of the code than its task seems to
require. If so, it may add code to a component that is not responsible
for it, or introduce a dependency that was not intended. Suppose that an
agent is asked to show a customer's balance on a web page, in a product
where one component is responsible for all access to the database. The
agent has not read that component, so it queries the database directly
from the page. Since the page works, and the code does not show what was
intended, the mistake can be hard to find.

Over time, many changes of this kind can produce architectural erosion,
in which the implemented architecture gradually departs from the
intended one. An agent or a reviewer who has a description of the
intended architecture can compare each change with it.

## Sources

- ISO/IEC/IEEE 42010:2022: architecture description.
- arc42: the building block view.
- Simon Brown, the C4 model: levels of abstraction.
- Dewayne E. Perry and Alexander L. Wolf, "Foundations for the Study of
  Software Architecture", 1992: architectural erosion.
- Neal Ford, Rebecca Parsons and Patrick Kua, _Building Evolutionary
  Architectures_, 2017: architectural fitness functions.
