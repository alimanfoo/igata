# Checks

Igata's automated checks are hooks, each defined in
`.pre-commit-config.yaml`.

## When they run

Every check runs at two moments:

- on each commit, over the files that the commit changes. The hooks are
  installed with `uvx pre-commit install`.
- in continuous integration, over every file, on every pull request and
  every push to main. `.github/workflows/checks.yml` defines this.

`uvx pre-commit run --all-files` runs them by hand, over every file.

## What they check

Every text file:

- `trailing-whitespace`: no line ends in whitespace.
- `end-of-file-fixer`: each file ends in one newline.
- `fix-byte-order-marker`: no file begins with a byte order mark.
- `check-merge-conflict`: no file holds the markers of a merge conflict.
- `forbid-invisible-characters`: no file holds an invisible character,
  such as a zero-width space.

Files of any kind:

- `check-added-large-files`: no file is larger than 500 KB.

Documentation:

- `markdownlint-cli2`: the Markdown is well formed.
- `prettier`: the Markdown is formatted in one way.
- `remark-validate-links`: each link within the repository leads to a
  file and heading that exist.
- `zensical`: the documentation site builds without a warning. The docs
  workflow runs this hook again, to build the site that it publishes.

Configuration:

- `check-yaml`: each YAML file can be parsed.
- `actionlint`: each GitHub Actions workflow is well formed.
- `zizmor`: each GitHub Actions workflow is secure.

## What prevents bypass

A commit hook can be skipped, or never installed, so what holds is
continuous integration. A ruleset on GitHub protects main: every change
to main is made by a pull request, which can be merged only when the
checks have passed in continuous integration. No one is exempt from the
ruleset.
