# Add Automated Checks

This practice concerns the automated checks that a project runs on each
change.

## Requirements

1. Add checks that suit the type of project, following current best
   practice for that type.
2. Add mechanisms that prevent the checks from being bypassed.
3. Maintain one document, which states where the checks are defined,
   when they run, and what prevents them from being bypassed.

## Recommendations

1. Keep the document at `docs/development/checks.md`.
2. Run the checks on every commit and in continuous integration. Where a
   check is not practical to run on every commit, run it in continuous
   integration alone.
3. When the project has an agent boot sequence, include among its steps
   installing the checks that run on every commit, if they are not
   already installed.
4. Protect the main branch, so that a change can be merged only when its
   checks pass.
5. When review repeatedly misses violations of a rule that can be
   checked automatically, add a check for it.

## Rationale

A rule that a coding agent must remember is easily broken once it drops
out of the agent's context. A rule that is checked automatically is
enforced in every session, and leaves review free for what cannot be
automated. A coding agent that meets a failing check may bypass it to
finish its work. An instruction not to is one more rule to remember; a
mechanism enforces the rule without being remembered. The document tells
people and coding agents where to see what is checked, and so what is
left to review.

## Sources

- Martin Fowler, "Continuous Integration", 2006.
- Paul M. Duvall, Steve Matyas and Andrew Glover, _Continuous
  Integration_, 2007.
- Shigeo Shingo, _Zero Quality Control: Source Inspection and the
  Poka-yoke System_, 1986.
- ISO/IEC/IEEE 12207:2017: the verification process.
