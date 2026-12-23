# Agent boot sequence

This practice concerns the steps that ground a coding agent in a
project, at the start of each session and after its context is
compacted.

## Requirements

1. State, in one place, the steps that a coding agent takes at the start
   of each session, before any other work.
2. In the same place, direct the agent to take the steps again after its
   context is compacted.

## Recommendations

1. State the steps in `AGENTS.md`, or its equivalent.
2. Include among the steps reading in full the documents that ground the
   project's work, such as its statement of practices, vocabulary and
   principles.

## Rationale

A coding agent begins each session with only what its context and the
repository give it. Without stated steps, it begins from whatever it
happens to read. Compaction replaces what it read with a summary, so
after a compaction it works from its own summary of the project's
documents, not from the documents themselves. Stated steps ground every
session in the same way, and taken again after a compaction, they
replace the summary with the documents.

## Sources

- Atul Gawande, _The Checklist Manifesto_, 2009: a checklist taken at
  each pause point in the work.
