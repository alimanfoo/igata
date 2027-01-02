# Audit the Project

## Requirements

1. In one document, define an audit programme: the set of audits that
   examine the whole project, and the focus of each. State when or how
   often each audit is conducted, and who decides to start it.
2. Give each audit written instructions, such as a methodology or a
   prompt, and link to them from the audit programme. In the
   instructions, state the audit's criteria: what the project is judged
   against.
3. Record each audit: its date, the commit that it examined, its
   findings, and whether each finding was fixed, deferred or rejected.

An audit of a large project may examine one part of it at a time.

## Recommendations

1. Keep the audit programme at `docs/development/audit-programme.md`,
   and the latest report of each audit in `docs/development/audits/`.
   State when each audit is conducted, and who decides to start it, in
   the [maintenance schedule](schedule-routine-maintenance.md).
2. Choose audits that suit the project, such as:
    - Semantic consistency, against the vocabulary.
    - Documentation, against the product as it is, and the documentation
      conventions.
    - Coding style, against the coding style guide.
    - Architecture, against the documented architecture.
    - Duplication and other code smells, against an established
      catalogue.
3. Keep each audit's instructions in a file of their own, such as a
   skill. If a coding agent conducts the audit, start a new session for
   it.
4. In the instructions, say what evidence a finding needs, what to leave
   out, and whether the auditor may fix what it finds.
5. Conclude each audit with a pull request that adds its report, and any
   fixes that the instructions allow.
6. If a finding is deferred, file an issue for it, and link to the issue
   from the report.
7. If a finding is rejected because the project departs from the
   criteria on purpose, say so where the next audit will read it, such
   as in the criteria or beside the code.

## Sources

- ISO 19011:2026, _Guidelines for auditing management systems_: the
  audit programme.
- Birgitta Böckeler, "Harness engineering for coding agent users" and
  "Maintainability sensors for coding agents", 2026: reviews of a whole
  codebase, repeated to detect drift.
- Martin Fowler, _Refactoring_, second edition, 2018: code smells.
