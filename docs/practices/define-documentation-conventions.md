# Define Documentation Conventions

Documentation conventions are the rules by which a project organises,
writes and maintains its documentation. This practice concerns how a
project defines them.

## Requirements

1. Make each document user documentation or developer documentation, and
   keep it in a location that shows which.
2. Give each kind of documentation one register, and write each of its
   documents in it.
3. Keep a documentation guide that states where each kind is kept, the
   register of each kind, and which documents are maintained.
4. If a change makes a maintained document inaccurate or incomplete,
   correct the document in the same change.

The README and `AGENTS.md`, or its equivalent, are entry points, and may
be kept where their readers look for them. Requirements 1 and 2 do not
apply to them.

## Recommendations

1. Keep the documentation guide at `docs/development/documentation.md`,
   and state in it the project's own conventions for its documentation.
2. Keep user documentation in `docs/`, outside `docs/development/`, and
   developer documentation in `docs/development/`.
3. Link from the README to the beginning of each kind.

## Sources

- IEEE Std 1063-2001, _Software User Documentation_.
- ISO/IEC/IEEE 26514:2022, _Design and development of information for
  users_.
- ISO 9001:2015, clause 7.5: maintained documented information.
