# Keep a Navigation Index

This practice concerns the index that coding agents use to navigate a
project's code and documentation.

## Requirements

1. Maintain a navigation index of the project's code and documentation.
2. Direct coding agents to consult the index before they search the
   repository, and tell them how to keep it up to date.

## Recommendations

1. Generate the index with an automated tool, such as
   [uncoded](https://alimanfoo.github.io/uncoded/).
2. In `AGENTS.md`, or its equivalent, include or refer to instructions
   for using and updating the index.
3. When the project has an agent boot sequence, include steps to update
   the index, and to load any instructions, skills or tools needed to
   use it.

## Rationale

A coding agent guesses names to search for, and fills the gaps from what
it already knows. What it does not guess, it does not find, and it
mistakes a partial picture for the whole. A navigation index shows it
what the repository contains before it searches. The repository changes
as the agent works, and an index that is out of date misleads it.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
