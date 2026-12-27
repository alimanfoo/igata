# Add Automated Checks

An automated check is a program that examines a change to a project and
reports whether the change passes. Linters and type checkers are used in
this way, and so are test suites. This practice concerns the checks that
a project runs on each change.

## Requirements

1. Choose checks that are appropriate to the type of project, following
   current best practice for that type, and add them to the project.
2. Set up mechanisms that prevent the checks from being bypassed.
3. Maintain a single document that says where the checks are defined,
   when they run, and what prevents them from being bypassed.

## Recommendations

1. Put the document in `docs/development/checks.md`.
2. Run the checks on every commit, and again in continuous integration.
   If a check is impractical to run on every commit, run it only in
   continuous integration.
3. If the checks are run by commit hooks, and the project has an agent
   boot sequence, include a step that installs any of the hooks that are
   missing.
4. Protect the default branch, so that no change can be merged into it
   until the checks have passed.
5. If reviewers repeatedly miss violations of a rule, and the rule can
   be checked automatically, add a check for it.

## Rationale

A check looks for the same mistakes in every change, whether a person or
a coding agent made it, and reports them before the change is reviewed.
Reviewers can then spend their time on things that cannot be checked
automatically.

Checks are particularly useful when the change is made by a coding
agent. In a long session, a rule that the agent was told to follow may
drop out of its context, and the agent may then break the rule; a check
can still detect the violation.

It is convenient to run the checks on every commit, since a mistake is
then reported while its author is still working on the change.
Unfortunately, a commit hook is easy to skip. An agent that is trying to
finish its work may skip one that fails, and may have forgotten an
instruction not to. The checks should therefore be run in continuous
integration as well. If a change can be merged only when they pass
there, the checks cannot be bypassed by skipping the hook.

A reviewer can consult the document to find out what has been checked
automatically, and so what is left to review.

## Sources

- Martin Fowler, "Continuous Integration", 2006.
- Paul M. Duvall, Steve Matyas and Andrew Glover, _Continuous
  Integration_, 2007.
- Shigeo Shingo, _Zero Quality Control: Source Inspection and the
  Poka-yoke System_, 1986.
- ISO/IEC/IEEE 12207:2017: the verification process.
