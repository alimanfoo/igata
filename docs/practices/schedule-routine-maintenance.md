# Schedule Routine Maintenance

## Requirements

1. Maintain one document that lists the project's routine maintenance:
   the upkeep that has to be done repeatedly. For each task, state when
   or how often it is done, and who or what starts it. Say what it
   involves, or link to a document that does.
2. Make sure that anyone can find out when each task was last done, even
   if nothing needed to be changed.

## Recommendations

1. Keep the document at `docs/development/maintenance-schedule.md`.
2. Consider tasks such as:
    - Dependencies: review the updates that an automated tool proposes.
    - Audits: conduct each audit in the
      [audit programme](audit-the-project.md).
    - Quality: measure each metric in the
      [quality standard](measure-quality.md) that is not measured
      automatically.
    - Outside references: check that what the project names but does not
      control, such as a model or a service, is still current.
3. Have a coding agent start automatically at regular intervals, and do
   the tasks that are due, except those that a person must start.
4. Do not keep two pull requests open for the same work. In the
   document, say whether a new run of a task replaces the pull request
   that an earlier run left open, as Dependabot does when a newer
   version comes out, or waits for it.

## Sources

- Open edX, "Ongoing Maintainer's Tasks".
- GitHub Agentic Workflows, "Automated repository maintenance".
- Don Syme and others, "The Impact of Automated Repository Maintenance
  Assistance", GitHub Next, 2026: pull requests that wait for review.
