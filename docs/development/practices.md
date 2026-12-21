# Practices

igata's statement of practices. igata follows its practices as they
stand in the same revision.

## Practices of igata

All are adopted, with each of their recommendations.

- [Statement of practices](../statement.md): this document.
- [Documentation](../documentation.md):
  [documentation.md](documentation.md).
- [Purpose](../purpose.md): [purpose.md](purpose.md).
- [Principles](../principles.md): [principles.md](principles.md).
- [Vocabulary](../vocabulary.md): [vocabulary.md](vocabulary.md).

## Practices particular to igata

- [Form of a practice](documentation.md#form-of-a-practice).
- [Checks](#checks).
- [Growth](#growth).

### Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

### Growth

A practice is added when a project's experience shows that it is needed.
A better adaptation can be proposed as a revision.
