# Use Issue Types and Templates

This practice concerns the types of issue that a project uses, and the
template for each type.

## Requirements

1. Define, in one document, the types of issue that the project uses.
2. Keep a template for each type, which sets out what an issue of that
   type should say.
3. In the document, state how each type is represented on the
   repository's host, such as by a label or a GitHub issue type, and
   where the templates are kept.
4. Instruct coding agents to give each issue that they file one of the
   types in the document, and to use the template for that type.

## Recommendations

1. Keep the document at `docs/development/issue-types.md`.
2. Keep the templates where the repository's host looks for them, such
   as `.github/ISSUE_TEMPLATE/` on GitHub.
3. Define at least these three types:
   - Bug report: describes a possible defect, in which the product does
     not behave as it is meant to.
   - Enhancement proposal: describes a proposed change to the product's
     behaviour, or an addition to it.
   - Maintenance task: describes work on the upkeep of the project,
     which leaves the product's behaviour as it is.
4. In each template, ask for at least:
   - Bug report: what happens, what should happen instead, how to
     reproduce it, and the version and environment in which it happens.
   - Enhancement proposal: what problem it would solve, and how the
     product should behave.
   - Maintenance task: what work is needed, and why it is worth doing.
5. When the project describes its product's behaviour, ask in the bug
   report template which of the described behaviours is contradicted, if
   any.
6. Have each template apply its type to the issue, such as by a label.

## Rationale

Different types of issue call for different work, and need different
information. A bug report, for example, must explain how to reproduce
the defect, while an enhancement proposal must explain the problem to be
solved. Defining the types helps to ensure that issues are classified
consistently, and a template for each type prompts its author for the
information needed. Without these, a coding agent may classify similar
issues differently, or omit information that is needed to resolve them.

## Sources

- GitHub Docs, "About issue and pull request templates" and "Managing
  issue types".
- The issue templates of CPython, Rust, Kubernetes, Go, VS Code and
  React.
- NumPy, "Development workflow": the prefixes BUG, ENH and MAINT.
- Emre Sülün, Metehan Saçakcı and Eray Tüzün, "An Empirical Analysis of
  Issue Templates Usage in Large-Scale Projects on GitHub", _ACM
  Transactions on Software Engineering and Methodology_, 2024.
