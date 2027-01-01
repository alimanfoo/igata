# Triage Issues

## Requirements

1. Define, in one document, the outcomes that triage can give an issue,
   and how each is represented on the repository's host.
2. In the document, state the criteria by which issues are judged.
3. Instruct coding agents to follow the document when they triage an
   issue.
4. Instruct coding agents to give an issue an outcome only with a
   person's agreement.

## Recommendations

1. Keep the document at `docs/development/triage.md`.
2. Define at least these outcomes:
    - Ready to implement: the work is agreed, and its scope is clear.
    - Needs information: facts are missing, without which the issue
      cannot be judged.
    - Needs discussion: the facts are known, but what to do about them
      is not settled.
    - Blocked externally: the work is agreed, but waits on something
      outside the project.
    - Closed: the issue will not be acted on, for instance because it
      duplicates another.
3. Include at least these criteria:
    - Bug report: does the product contradict the description of its
      behaviour?
    - Enhancement proposal: does it serve the project's purpose, and
      agree with its principles?
    - Maintenance task: is it worth doing, and does it leave the
      product's behaviour as it is?
4. Have whoever triages an issue first verify its claims against the
   project as it is now, and look for other issues that cover it. If its
   type is wrong, have them correct it.
5. As well as applying the outcome's label or closing the issue, post a
   comment that gives the reason and anything else that was settled.

## Sources

- Kubernetes, "Issue Triage Guidelines".
- Python Developer's Guide, "Triaging an issue".
- Rust Forge, "Issue triaging".
- Visual Studio Code wiki, "Issues Triaging".
- pandas, "pandas maintenance": issue triage.
