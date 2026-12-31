# Keep a Coding Style Guide

## Requirements

1. Keep one coding style guide that states the project's conventions for
   writing code, such as how things are named, how code is documented,
   and which features of the language are used or avoided.
2. If a language that the project uses has an established style guide,
   base the project's guide on it. Name it there, and state only what
   the project adds to it or changes.
3. Instruct coding agents to follow the project's guide in all the code
   that they write, even where the code around it does not.

## Recommendations

1. Keep the guide at `docs/development/coding-style.md`.
2. Where possible, enforce the guide with automated checks, such as a
   formatter and a linter.
3. In the guide, link to where these checks are configured, rather than
   restating all of their rules.
4. Illustrate each convention with a short example, and give its reason
   where it is not obvious.

## Sources

- PEP 8, _Style Guide for Python Code_.
- PEP 257, _Docstring Conventions_.
- Google Style Guides.
- Brian W. Kernighan and P. J. Plauger, _The Elements of Programming
  Style_, 1974.
