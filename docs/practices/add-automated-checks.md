# Add Automated Checks

An automated check is a program that verifies a change to a project; the
change either passes or fails. Linters, type checkers and test suites
can all be used as checks. This practice concerns the checks that a
project runs on each change.

## Requirements

1. Add checks that suit the type of project, following current best
   practice for that type.
2. Add mechanisms that prevent the checks from being bypassed.
3. Maintain one document that says where the checks are defined, when
   they run, and what prevents them from being bypassed.

## Recommendations

1. Keep the document at `docs/development/checks.md`.
2. Run the checks on every commit and in continuous integration. If it
   is not practical to run a check on every commit, run it in continuous
   integration alone.
3. If the project has an agent boot sequence, include a step that
   installs any missing commit hooks.
4. Protect the default branch, so that a change can be merged only when
   its checks pass.
5. If reviewers repeatedly miss violations of a rule that can be checked
   automatically, add a check for it.

## Sources

- Martin Fowler, "Continuous Integration", 2006.
- Paul M. Duvall, Steve Matyas and Andrew Glover, _Continuous
  Integration_, 2007.
- Shigeo Shingo, _Zero Quality Control: Source Inspection and the
  Poka-yoke System_, 1986.
- ISO/IEC/IEEE 12207:2017: the verification process.
