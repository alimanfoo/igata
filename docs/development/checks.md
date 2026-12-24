# Checks

Igata's automated checks are the hooks defined in
`.pre-commit-config.yaml`.

## When they run

Every check runs at two moments:

- on each commit, over the files that the commit changes. The hooks are
  installed with `uvx pre-commit install`, which is a step of the boot
  sequence in `AGENTS.md`.
- in continuous integration, over every file, on every pull request and
  every push to main. `.github/workflows/checks.yml` defines this.

`uvx pre-commit run --all-files` runs them manually, over every file.

## What prevents bypass

A commit hook can be skipped, or never installed, so the checks are
enforced in continuous integration. A ruleset on GitHub protects main:
every change to main is made by a pull request, which can be merged only
when the checks have passed in continuous integration. No one is exempt
from the ruleset.
