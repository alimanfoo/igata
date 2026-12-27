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

## Rationale

Many repositories are too large to fit in the context window of a coding
agent, so the agent must decide which files to read. An index is useful
here, since the agent can look over an outline of the whole repository
before it searches for anything.

An agent that has no index tends to begin by searching for words that it
expects to find. This works if it guesses the right words, but a search
returns only what matches them, so the agent may miss something relevant
without realising it. Suppose that an agent has to change the way that
dates are printed. It searches for `format_date`, finds one function,
and changes it. However, some of the dates are printed by another
function, called `to_iso`, which the search did not return. An entry for
`to_iso` in the index would show that there is another place to look.

The index must be updated as the work goes on, because the agent itself
is changing the repository. An index that is out of date can mislead the
agent, for example by sending it to a function that has been renamed.

## Sources

- Universal Ctags: the index of language objects.
- Aider: the repository map.
