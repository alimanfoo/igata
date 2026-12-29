# Pull requests

Every change to Igata is made through a pull request to main. These
conventions apply to each one.

## Description

Write the description from the template,
[`.github/pull_request_template.md`](https://github.com/alimanfoo/igata/blob/main/.github/pull_request_template.md?plain=1).
A coding agent must open the template itself, because GitHub does not
show it when a pull request is opened through the API.

If a later commit changes what the pull request does, update the
description.

## Review

1. Finish the work, and make sure that its checks pass. If a coding
   agent is working interactively with a person, the two must agree that
   the work is finished. Keep the pull request a draft until step 4.
2. Have an
   [independent coding agent](vocabulary.md#independent-coding-agent)
   review it.
3. Post the review on the pull request, word for word, with an answer to
   each finding, in the [form below](#form-of-a-review).
4. Mark the pull request as ready for review, and ask a person to review
   it.

A trivial correction, such as a typing error or a broken link, needs no
independent review.

### Form of a review

```markdown
## Independent review

> The first finding, word for word.

**Accepted.** What was changed, and in which commit.

> The second finding, word for word.

**Rejected.** Why it does not hold.

> The third finding, word for word.

**Deferred.** Why it is left for later.
```

If the review has no findings, the comment says so.

## Merging

A coding agent must not merge a pull request to main without explicit
authorisation from a person.
