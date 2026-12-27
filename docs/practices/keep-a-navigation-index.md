# Keep a Navigation Index

A navigation index is an outline of what a project's code and
documentation contain. For each source file, it might list the functions
and classes that the file defines; for each document, it might list the
headings. A coding agent uses the index to find what is relevant to its
task. This practice concerns how a project keeps such an index and uses
it.

## Requirements

1. Make a navigation index that covers both the code and the
   documentation of the project, and maintain it.
2. Tell coding agents to look in the index before they search the
   repository, and explain to them how to keep it up to date.

## Recommendations

1. Use an automated tool to generate the index. One such tool is
   [uncoded](https://alimanfoo.github.io/uncoded/).
2. If the project has an agent boot sequence, make updating the index
   one of its steps, together with loading whatever instructions, skills
   or tools an agent needs in order to use it.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
