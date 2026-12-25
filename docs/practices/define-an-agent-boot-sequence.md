# Define an Agent Boot Sequence

This practice concerns the steps that ground a coding agent in a
project, at the start of each session and after its context is
compacted.

## Requirements

1. State, in one place, the steps that a coding agent takes at the start
   of each session, before it answers anyone or does any work.
2. In the same place, direct the agent to take the steps again after its
   context is compacted, before it goes on.

## Recommendations

1. State the steps in `AGENTS.md`, or its equivalent.
2. Include among the steps reading the maintained developer
   documentation in full. A document that only one task needs may be
   left out, if the agent is directed to read it before that task.

## Rationale

A coding agent begins each session with only what its context and the
repository give it. Without stated steps, it begins from whatever it
happens to read. Compaction replaces what it read with a summary, so
after a compaction it works from its own summary of the project's
documents, not from the documents themselves. Stated steps ground every
session in the same way, and taken again after a compaction, they
replace the summary with the documents.

What is read takes up context in every session, so a document that only
one task needs can wait for that task. A document that bears on every
task is read however long it is: a coding agent that has not read how
the product is meant to behave may change that behaviour by accident.

## Sources

- Atul Gawande, _The Checklist Manifesto_, 2009: a checklist taken at
  each pause point in the work.
