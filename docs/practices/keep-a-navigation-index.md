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
2. Meet requirement 2 through `AGENTS.md`, or its equivalent.
3. When the project has an agent boot sequence, include among its steps
   updating the index, and loading any instructions, skills or tools
   needed to use it.

## Rationale

A coding agent searches for the names that it guesses, and fills the
gaps from what it already knows. What it does not guess, it does not
find, and it takes a partial picture for the whole. A navigation index
shows it what the repository holds before it searches. A coding agent
also changes the repository as it works, and an index that is not
updated to match becomes misleading.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
