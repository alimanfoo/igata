# Statement of practices

igata follows its practices as they stand in the same revision.

## Practices of igata

### [Statement of practices](../statement.md)

Adopted, with each of its recommendations, in this document.

### [Documentation](../documentation.md)

Adopted, with each of its recommendations, in
[documentation.md](documentation.md).

### [Purpose](../purpose.md)

Adopted, with each of its recommendations, in [purpose.md](purpose.md).

### [Principles](../principles.md)

Adopted, with each of its recommendations, in
[principles.md](principles.md).

### [Vocabulary](../vocabulary.md)

Adopted, with each of its recommendations, in
[vocabulary.md](vocabulary.md).

## Practices particular to igata

### Checks

The hooks in `.pre-commit-config.yaml` run on every commit, and
continuous integration runs them on every pull request and every push to
main. They are never bypassed. They are installed with
`uvx pre-commit install`, and run on every file with
`uvx pre-commit run --all-files`.

### Growth

A practice is added when a project's experience shows that it is needed.
A better adaptation can be proposed as a revision.
