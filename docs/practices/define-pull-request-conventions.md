# Define Pull Request Conventions

## Requirements

1. Keep a template for pull requests, which sets out what the
   description of a pull request should say.
2. In one document, state the project's conventions for pull requests,
   and link to the template.
3. Instruct coding agents to follow the conventions, and to use the
   template.

## Recommendations

1. Keep the document at `docs/development/pull-requests.md`.
2. Keep the template where the repository's host looks for it, such as
   `.github/pull_request_template.md` on GitHub.
3. In the template, ask for at least:
   - What the change does, and why.
   - Which issues it addresses, and which of them it resolves.
   - Evidence that the checks pass, that the maintained documents are
     still accurate, and that whatever the change replaces has been
     removed.
4. In the conventions, require at least that:
   - Each pull request to the default branch is reviewed by a coding
     agent other than its author, and then approved by a person, before
     it is merged.
   - The description of a pull request is updated when a later commit
     changes what it does.

## Sources

- GitHub Docs, "Creating a pull request template for your repository".
- Google, "Engineering Practices Documentation": the description of a
  change, and code review.
- LLVM, "AI Tool Use Policy": review by a person of what a coding agent
  writes.
