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
2. Only then, have an
   [independent coding agent](vocabulary.md#independent-coding-agent)
   review it.
3. Post the review on the pull request, word for word, with a response
   to each finding from whoever made the change. Put both in one
   comment, in the [form below](#form-of-a-review).
4. Ask a person to review the pull request.

### Form of a review

```markdown
## Independent review

> The first finding, word for word.

**Accepted.** What was changed, and in which commit.

> The second finding, word for word.

**Rejected.** Why it does not hold.

> The third finding, word for word.

**Deferred.** Why it is left for later, and the issue that records it.
```

If the review has no findings, the comment says so.

## Merging

A coding agent never merges a pull request to main without explicit
authorisation from a person.
