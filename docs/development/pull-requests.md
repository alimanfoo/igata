# Pull requests

Every change to Igata is made through a pull request to main. These
conventions apply to each one.

## Description

Write the description from the template,
[`.github/pull_request_template.md`](https://github.com/alimanfoo/igata/blob/main/.github/pull_request_template.md?plain=1).

If a later commit changes what the pull request does, update the
description.

## Review

1. Finish the work, and make sure that its checks pass. If a coding
   agent is working interactively with a person, the two must agree that
   the work is finished. Keep the pull request a draft until step 4.
2. Have an
   [independent coding agent](vocabulary.md#independent-coding-agent)
   review it. The agent follows the
   [review guide](pull-request-review.md).
3. Post the review on the pull request, word for word, with an answer to
   each finding, in the
   [form that the practice gives](../practices/define-pull-request-conventions.md#recommendations).
4. Mark the pull request as ready for review, and ask a person to review
   it.

Steps 2 and 3 may be left out where a review would cost more than it
gives, such as for a typing error or a broken link.

## Merging

A coding agent must not merge a pull request to main without explicit
authorisation from a person.
