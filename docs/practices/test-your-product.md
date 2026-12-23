# Test Your Product

This practice concerns the tests of a project's product: runs of it, or
of part of it, that show whether it behaves as expected.

## Requirements

1. Add tests that suit the type of project, following current best
   practice for that type.
2. Maintain one document, which states each kind of test that the
   project has, what it establishes, and when and how it is run.

## Recommendations

1. Keep the document at `docs/development/testing.md`.
2. Run the tests as automated checks, where that is practical.
3. Where the product includes code, measure the branch coverage of its
   unit tests, and require it to be 100%.
4. Where a kind of test is costly, or acts on anything outside the
   project, state who decides when it is run.
5. When the project describes its product's behaviour, support each
   behaviour with tests, both of the parts that combine to produce it
   and of how those parts work together.

## Rationale

A coding agent runs whatever tests it finds, and takes their passing as
proof that the product works. It cannot tell from the tests alone what
each kind establishes, or which kinds are run only before a release. The
document tells it.

A behaviour comes from parts working together, so no single test shows
it. A coding agent readily tests each part with stand-ins for its
neighbours, but each stand-in holds the agent's own assumption about the
neighbour. Every test can then pass while the behaviour is broken.

Complete coverage leaves no gap to argue over, though it shows only that
the code was run, not that a test would notice a fault in it.

## Sources

- Edsger W. Dijkstra, "Notes on Structured Programming", 1970: testing
  shows the presence of bugs, never their absence.
- Mike Cohn, _Succeeding with Agile_, 2009: the test pyramid.
- Steve Freeman and Nat Pryce, _Growing Object-Oriented Software, Guided
  by Tests_, 2009: levels of testing.
- ISO/IEC/IEEE 29119-1:2022: the general concepts of software testing.
