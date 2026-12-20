# Documentation layout

A project keeps its product documentation in `docs/`, and its
development documentation in `docs/development/`.

## What it asks

- **Product documentation** goes in `docs/`: what the software does and
  how to use it, such as a guide, a reference and a changelog.
- **Development documentation** goes in `docs/development/`: how the
  software is built and kept true, such as the project's vocabulary, its
  architecture, its standard and its adoption record. A document that
  another practice asks for goes here, unless that practice says
  otherwise.
- **The README**, at the repository's root, says what the product is and
  links into both.
- **A documentation site**, if the project has one, divides its pages in
  the same way.

## Reason

A reader can tell from a document's path whether it is about using the
product or building it, and so whether it is for them. An agent finds a
project's development documentation in the same place in every project
that follows this practice.

## How to tell

- No development document is outside `docs/development/`, and no product
  document is inside it.
- The documentation site's navigation, if there is a site, has the same
  two parts.

## Sources

- Scena's documentation site, which divides its pages into a user guide
  and development.
