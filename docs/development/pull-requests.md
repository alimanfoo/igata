# Pull requests

Every change to Igata is made through a pull request to main. These
conventions apply to each one.

## Description

Write the description from the
[template](https://github.com/alimanfoo/igata/blob/main/.github/pull_request_template.md).
A coding agent must open the template itself, because GitHub does not
show it when a pull request is opened through the API.

If a later commit changes what the pull request does, update the
description.

## Review

1. Keep the pull request a draft until the work is finished and its
   checks pass, then mark it as ready for review. If a person is working
   with the author, the two of them first agree that it is ready.
2. Only then, have a coding agent other than the author review it. This
   may be a subagent of the author's session, if it starts without that
   session's context.
3. Post the review on the pull request, word for word. The author says
   there how each finding was addressed, or why it was not.
4. Ask a person to review the pull request.

## Merging

A coding agent never merges a pull request to main without explicit
authorisation from a person.
