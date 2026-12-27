# Keep a Navigation Index

A navigation index is an outline of a project's code and documentation,
which coding agents use to find what is relevant to a task. It might
list the files, the functions that each file defines, and the headings
of each document. This practice concerns how a project keeps and uses
one.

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

## Rationale

A repository is often too large for a coding agent's context window, so
the agent has to choose what to read. A navigation index gives it an
outline of the repository to choose from, before it searches. Without
one, an agent tends to guess search terms, and since a search finds only
what matches them, the agent may miss something relevant, and may not
realise that anything is missing. For example, an agent looking for the
code that formats dates might search for `format_date`, and miss a
function called `to_iso` that formats some of them.

The index has to be updated as the agent works, because the repository
changes and an index that is out of date can mislead the agent.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
