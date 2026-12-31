# Pull request review

This guide states what a reviewer should look for in a pull request. An
independent coding agent follows it when it
[reviews a pull request](pull-requests.md#review).

## Questions for every pull request

1. Does the change do what its issue asks, and no more?
2. Is it correct? Each statement should be true, including those about
   other tools, and should agree with the rest of the documentation.
3. Could something simpler do the same?
4. Is every document still accurate and complete, including the
   changelog?
5. Has whatever the change replaces or leaves unused been removed?
6. Does the prose follow the [documentation guide](documentation.md)?

## Questions for each type of change

- Bug: is the cause corrected wherever it occurs?
- Enhancement: could a project follow the practice or technique without
  having to guess?
- Maintenance: is the meaning of every practice and technique unchanged?

## How to review

- Judge the change itself, and not the pull request's description of it.
- Number the findings, the most important first. Say why each one
  matters, and give the evidence.
- Leave out what the [checks](checks.md) will catch.
- Do not edit anything. Whoever made the change decides which findings
  are worth acting on.
