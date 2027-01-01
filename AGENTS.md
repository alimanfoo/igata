# Working on Igata

## Boot sequence

At the start of each session, before you answer anyone or do any work,
take these steps:

1. Run `uv run uncoded sync`, to update the navigation index, and load
   the `uncoded-doc-navigation` skill, which says how to use the index
   and keep it up to date.
2. Read all of the [developer documentation](docs/development/index.md)
   in full, and follow it.
3. Read each of the [techniques](docs/index.md#techniques) in full, and
   apply each at the moments it serves.
4. If the commit hooks are not installed, run `uvx pre-commit install`,
   so that the [checks](docs/development/checks.md) run on each commit.

After your context is compacted, take the steps again before you go on.

## Standing instructions

- Always follow the [one-piece flow](docs/techniques/one-piece-flow.md)
  technique in conversation.
- Do not comment on a notification from a hook or from GitHub, or on a
  scheduled wake-up, unless you act on it. Such comments distract from
  the conversation.
