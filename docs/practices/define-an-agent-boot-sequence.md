# Define an Agent Boot Sequence

An agent boot sequence is the series of steps by which a coding agent
prepares to work on a project. The agent takes them at the start of each
session, and again after its context is compacted. This practice
concerns how a project defines the sequence.

## Requirements

1. State, in one place, the steps that a coding agent takes at the start
   of each session, before it answers anyone or does any work.
2. In the same place, direct the agent to take the steps again after its
   context is compacted, before it goes on.

## Recommendations

1. State the steps in `AGENTS.md`, or its equivalent.
2. Include a step to read the maintained developer documentation in
   full, except for any document that only one task needs.

## Sources

- Atul Gawande, _The Checklist Manifesto_, 2009: a checklist taken at
  each pause point in the work.
