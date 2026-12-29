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
4. In the conventions, require at least these steps for each pull
   request to the default branch, in this order:
    1. The work is finished and its checks pass. If a coding agent is
       working interactively with a person, the two agree that the work
       is finished. The pull request is still a draft.
    2. An independent coding agent reviews it: one that does not have
       the context of the session that made the change.
    3. The review is posted on the pull request, word for word, with an
       answer to each finding.
    4. The pull request is marked as ready for review, and a person
       reviews it.

    Steps 2 and 3 may be left out where a review would cost more than it
    gives, such as for a trivial correction or an automated update of a
    dependency.

5. In the conventions, require that the review and the answers are
   posted in one comment, in the form below. The findings are numbered.
   Each is accepted, with what was changed, or rejected or deferred,
   with the reason. If the review has no findings, the comment says so.

    ```markdown
    ## Independent agent review

    > 1. The first finding, word for word.

    **Accepted.** What was changed, and in which commit.

    > 2. The second finding, word for word.

    **Rejected.** Why nothing was changed.

    > 3. The third finding, word for word.

    **Deferred.** Why it is left for later.
    ```

6. In the conventions, require that the description of a pull request is
   updated if a later commit changes what the pull request does.
7. If several people work on the project, configure the repository's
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
