# Keep a Pull Request Review Guide

## Requirements

1. Keep one document that states what a reviewer should look for in a
   pull request.
2. Instruct coding agents to follow the document when they review a pull
   request.

A review with a focus of its own, such as coherence or security, need
not follow the document, if another review does.

## Recommendations

1. Keep the document at `docs/development/pull-request-review.md`.
2. Include at least these questions for every pull request:
    - Does the change do what its issue asks, and no more?
    - Is it correct?
    - Could something simpler do the same?
    - Are the maintained documents still accurate and complete?
    - Has whatever the change replaces or leaves unused been removed?
3. Include questions for each type of change, such as:
    - Bug: is there a test that fails without the fix and passes with
      it?
    - Enhancement: do tests cover the new behaviour?
    - Maintenance: is the product's behaviour unchanged?
4. Ask the reviewer to judge the change itself, and not the pull
   request's description of it.
5. Ask the reviewer to number the findings, the most important first.
   Each finding should say why it matters, and give the evidence. The
   guide may limit how many are reported.
6. Ask the reviewer to leave out what the automated checks will catch.
7. Leave it to whoever made the change to decide which findings are
   worth acting on.

## Sources

- Google, "What to look for in a code review".
- Martin Fowler, _Refactoring_, second edition, 2018: dead code.
- pandas, `pandas-review`: a guide that coding agents follow to review a
  pull request.
