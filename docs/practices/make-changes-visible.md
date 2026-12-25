# Make Changes Visible

This practice concerns how changes to a project are made visible to
everyone who works on it.

## Requirements

1. Before starting a change, make sure that an open issue says what is
   needed and why.
2. Make every change to the default branch through a pull request.
3. In each pull request, link to the issues that it addresses, and say
   which of them it resolves.

A project may exempt some kinds of change from requirement 1, such as
trivial corrections, if it states which.

## Recommendations

1. Protect the default branch, so that it can be changed only through a
   pull request.
2. Open each pull request as a draft, as early as possible, so that
   others can see work in progress.

## Rationale

A coding agent tends to go straight from a request to a change. The
reason stays in its session, out of sight, and others learn of the
change only once it is finished, when it is harder to question. If the
need is written down first, and the work is done in the open, people can
question both while there is still time, and can find out later why the
change was made.

## Sources

- The Go project, "Contribution Guide": an issue for every change but
  the trivial.
- GitHub, "GitHub flow": changes by pull request, and drafts for early
  feedback.
- Karl Fogel, _Producing Open Source Software_, 2005: avoid private
  discussions.
- Kanban University, _The Official Guide to the Kanban Method_:
  visualize.
