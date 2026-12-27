# Keep a Navigation Index

A navigation index is an outline of a project's code and documentation,
which coding agents use to find what is relevant to a task. This
practice concerns how a project keeps and uses one.

## Requirements

1. Maintain a navigation index of the project's code and documentation.
2. Direct coding agents to consult the index before they search the
   repository, and tell them how to keep it up to date.

## Recommendations

1. Generate the index with an automated tool, such as
   [uncoded](https://alimanfoo.github.io/uncoded/).
2. If the project has an agent boot sequence, include steps that update
   the index, and that load any instructions, skills or tools needed to
   use it.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
