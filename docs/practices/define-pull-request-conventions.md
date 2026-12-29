# Define Pull Request Conventions

## Requirements

1. Keep a template for pull requests, which sets out what the
   description of a pull request should say.
2. In one document, state the project's conventions for pull requests,
   and link to the template.
3. Instruct coding agents to follow the conventions, and to use the
   template.
4. Instruct coding agents never to merge a pull request to the default
   branch without explicit authorisation from a person.

## Recommendations

1. Keep the document at `docs/development/pull-requests.md`.
2. Keep the template where the repository's host looks for it, such as
   `.github/pull_request_template.md` on GitHub.
3. In the template, ask for at least:
   - What the change does, and why.
   - Which issues it addresses, and which of them it resolves.
4. In the conventions, require at least that:
   - Each pull request stays a draft until the work is finished and its
     checks pass.
   - A pull request to the default branch is reviewed only after it is
     marked ready, by an independent coding agent and then by a person.
   - The coding agent's review is posted on the pull request, word for
     word, and whoever made the change says there how each finding was
     addressed, or why it was not. One comment can hold the review and
     the answers: it quotes each finding, then says whether the finding
     was accepted, rejected or deferred, and why.
   - If a later commit changes what a pull request does, its description
     is updated.
5. If several people work on the project, configure the repository's
   host to require that each pull request to the default branch is
   approved by a person other than the one on whose behalf it was
   opened.

## Sources

- GitHub Docs, "Creating a pull request template for your repository",
  and "Available rules for rulesets": required approvals.
- Google, "Engineering Practices Documentation": the description of a
  change, and code review.
- LLVM, "AI Tool Use Policy": review by a person of what a coding agent
  writes.
