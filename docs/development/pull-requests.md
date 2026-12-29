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
   checks pass, then mark it as ready for review. A coding agent that is
   working with a person first agrees with them that it is ready.
2. Only then, have a coding agent review it, other than the one that
   made the change. This may be a subagent, if it starts without the
   context of the session that made the change.
3. Post the review on the pull request, word for word. Whoever made the
   change says there how each finding was addressed, or why it was not.
4. Ask a person to review the pull request.

## Merging

A coding agent never merges a pull request to main without explicit
authorisation from a person.
