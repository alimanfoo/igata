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
3. Include at least these criteria, one for each
   [type of issue](use-issue-types-and-templates.md#recommendations):
    - Bug report: does the product fail to behave as it is meant to? If
      its behaviour is documented, judge by the documentation.
    - Enhancement proposal: does it serve the project's purpose, and
      agree with its principles?
    - Maintenance task: is it worth doing, and does it leave the
      product's behaviour as it is?
4. In the document, require these steps before an issue is judged:
   verify its claims against the project as it is now, correct its type
   if that is wrong, and look for other issues that cover it.
5. In the document, require a comment on each issue that is triaged,
   which gives the reason for its outcome and anything else that was
   settled.

## Sources

- Kubernetes, "Issue Triage Guidelines".
- Python Developer's Guide, "Triaging an issue".
- Rust Forge, "Issue triaging".
- Visual Studio Code wiki, "Issues Triaging".
- pandas, "pandas maintenance": issue triage.
