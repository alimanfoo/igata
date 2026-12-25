# Keep a Changelog

This practice concerns the record of the changes that a project's users
would notice.

## Requirements

1. Keep one changelog, which records, for each release, each change that
   the project's users would notice.
2. Record each such change in the changelog by the release that includes
   it.

## Recommendations

1. Keep the changelog at `docs/changelog.md`.
2. Record each such change in the changelog as part of the change
   itself, in a section for unreleased changes.
3. Follow the published standard
   [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/): the
   newest release first, and each release's changes grouped by kind.
4. Write each entry for the project's users.

## Rationale

When a product has a new release, its users need to know what has
changed for them, so that they can decide whether to take it, and what
to do if they do. The commit history records every change, in the terms
of those who made it, and does not say which ones users would notice.

A coding agent makes more changes than a person reads. If a change is
not recorded when it is made, it is reconstructed from the history at
the release, and what users would notice is partly lost.

## Sources

- Keep a Changelog 1.1.0.
