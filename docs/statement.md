# Statement of practices

A project states, in one document, the practices that it follows. The
statement is the entry point to the project's development
documentation.

## Requirements

1. The project shall maintain one statement of practices, which lists
   each practice that the project follows.
2. For each practice of igata, the statement shall state whether the
   project adopts it, conforming to it as stated, adapts it, or declines
   it. For an adapted practice, it shall state each requirement that the
   project modifies or omits, with the reason. For a declined practice,
   it shall state the reason.
3. The statement shall identify the release of igata that the project
   conforms to.
4. The statement shall state each practice particular to the project,
   or link to the document that states it.
5. The statement shall link to each practice that it lists, and to each
   document that those practices require.
6. The project's development documentation shall direct anyone who
   develops the project to read the statement, and the documents that
   it links to, before working on the project.
7. The project's other documents shall refer to the practices of igata,
   and shall not reproduce them.

A departure from a recommendation of a practice is not an adaptation
of the practice. The project may move to a later release of igata at
any time, by revising the statement.

## Recommendations

1. The statement should record each departure from a recommendation of
   a practice that the project adopts or adapts.
2. The statement should be kept at `docs/development/practices.md`.
3. A file that the program running a coding agent reads from a fixed
   location, such as `AGENTS.md`, should direct the agent to the
   statement and do nothing else.

## Rationale

Anyone who develops a project, person or coding agent, needs to know
which practices apply to it. When the practices are stated in one place,
and every document they require is linked from it, nothing that applies
is missed, and nothing that does not apply is followed. A practice that
a project adapts or declines is recorded with the reason, so that the
decision can be reviewed. A project that refers to igata's practices,
rather than reproducing them, cannot hold a copy that has diverged from
them.

Adopting a practice, then adapting it, follows the stages of mastery in
the Japanese arts, 守破離 _shuhari_: keep the form, then adapt it, then
make it one's own.

## Conformance

Conformance is determined by review of the statement against each
igata practice and each practice particular to the project, of the
development documentation against requirement 6, and of the project's
other documents against requirement 7.

## Sources

- ISO/IEC 27001:2022, _Information security, cybersecurity and privacy
  protection — Information security management systems — Requirements_:
  the Statement of Applicability, which states the controls that apply,
  and the reason for the exclusion of each that does not.
- ISO/IEC/IEEE 12207:2017, _Systems and software engineering — Software
  life cycle processes_: the tailoring of standard processes to a
  project, with the tailoring recorded.
- CMMI: a project's defined process, tailored from an organization's
  set of standard processes.
