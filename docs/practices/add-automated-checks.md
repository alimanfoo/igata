# Add Automated Checks

An automated check is a program, such as a linter or a type checker,
that examines a change to a project and reports whether it passes. This
practice concerns the checks that a project runs on each change.

## Requirements

1. Add checks that suit the type of project, following current best
   practice for that type.
2. Add mechanisms that prevent the checks from being bypassed.
3. Maintain one document that states where the checks are defined, when
   they run, and what prevents them from being bypassed.

## Recommendations

1. Keep the document at `docs/development/checks.md`.
2. Run the checks on every commit and in continuous integration. If a
   check is not practical to run on every commit, run it in continuous
   integration alone.
3. If the project has an agent boot sequence, include a step that
   installs any checks that run on every commit and are not yet
   installed.
4. Protect the default branch, so that a change can be merged only when
   its checks pass.
5. If review repeatedly misses violations of a rule that can be checked
   automatically, add a check for it.

## Rationale

In a long session, a rule that a coding agent read at the start may drop
out of its context, and the agent may then break it. If the rule is
checked automatically, the mistake is still caught, and reviewers can
spend their time on things that cannot be checked automatically.

An agent that is trying to finish its work may bypass a check that
fails, for example by skipping the commit hook. An instruction not to do
this can be forgotten like any other, which is why the practice asks for
mechanisms that prevent it.

The document tells people and coding agents where the checks are
defined. Anyone reviewing a change can use it to find out what has
already been checked, and what is left to review.

## Sources

- Martin Fowler, "Continuous Integration", 2006.
- Paul M. Duvall, Steve Matyas and Andrew Glover, _Continuous
  Integration_, 2007.
- Shigeo Shingo, _Zero Quality Control: Source Inspection and the
  Poka-yoke System_, 1986.
- ISO/IEC/IEEE 12207:2017: the verification process.
