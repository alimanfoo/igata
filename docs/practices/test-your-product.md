# Test Your Product

A test runs a product, or one of its components, to evaluate whether it
behaves as expected. This practice concerns the tests of a project's
product.

## Requirements

1. Add tests that suit the type of project, following current best
   practice for that type.
2. Maintain one document that lists each kind of test that the project
   has, and says what it establishes, and when and how it is run.

## Recommendations

1. Keep the document at `docs/development/testing.md`.
2. Run the tests as automated checks, if that is practical.
3. If the product includes code, measure the branch coverage of its unit
   tests, and require it to be 100%.
4. If a kind of test is costly, or acts on anything outside the project,
   state who decides when it is run.
5. If the project describes its product's behaviour, support each
   behaviour with tests, both of the components that produce it and of
   their integration.

## Sources

- Edsger W. Dijkstra, "Notes on Structured Programming", 1970: testing
  shows the presence of bugs, never their absence.
- Mike Cohn, _Succeeding with Agile_, 2009: the test pyramid.
- Steve Freeman and Nat Pryce, _Growing Object-Oriented Software, Guided
  by Tests_, 2009: levels of testing.
- ISO/IEC/IEEE 29119-1:2022: the general concepts of software testing.
