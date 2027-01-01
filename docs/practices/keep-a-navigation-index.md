# Keep a Navigation Index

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
3. Update the index in a commit hook as well, so that it stays current
   during a session.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
