# Changelog

What has changed in each release of Igata.

## Unreleased

### Added

New practices:

- Measure Quality: define quality metrics for the product, with a target
  for each, and record the latest measurements.
- Document Your Architecture: describe the product's components, and
  what each depends on.
- State Your Compatibility Policy: state what users can rely on from one
  release to the next, and which changes are breaking changes.
- Keep a Navigation Index: maintain an index of the code and
  documentation, and direct coding agents to consult it.
- Make Changes Visible: raise an issue before starting a change, and
  make the change through a pull request.
- Use Issue Types and Templates: define the types of issue that the
  project uses, and keep a template for each.

### Changed

- The practices use established technical terms where they had
  paraphrased them. No requirement or recommendation changes in meaning.
- Eight practices are reworded in places, so that their sentences read
  more naturally: State Your Development Practices, Describe Product
  Behaviour, Add Automated Checks, Define an Agent Boot Sequence, Keep a
  Changelog, Keep a Vocabulary, State Your Purpose and Define Your
  Product. The rewording changes no requirement or recommendation in
  meaning or number.
- The rationales of nine practices, and of the One-piece flow technique,
  no longer repeat what the practice or technique already says. The
  rationale of Keep a Changelog now says why a project keeps one, and
  that of Test Your Product why a project tests. No requirement,
  recommendation or instruction changes.
- The Refinement technique is now called Reflection, and has moved to
  `docs/techniques/reflection.md`. Its instructions now say plainly that
  it repeats: after each change, the agent looks back at the whole of
  the work again, and it stops only when no change would give more than
  it takes away. Links to it on main have changed; links at a release
  tag still work.
- The Document Your Release Process practice gains requirement 4, for
  projects that state a compatibility policy.
- The Add Automated Checks practice now recommends that an agent boot
  sequence installs the commit checks only if they are not already
  installed. Installing them again gains nothing, and when several
  coding agents do so at once in one clone, pre-commit can be left
  refusing every commit.
- The Add Automated Checks practice now says "default branch" where it
  said "main branch", which could be taken for a branch named `main`.
- The Define an Agent Boot Sequence practice no longer recommends that
  every session reads a document that only one task needs.
- The Describe Product Behaviour practice no longer requires that the
  behaviour is described in one document, so that a complex product can
  describe it in several. One document is now a recommendation.
- The Describe Product Behaviour practice no longer says that behaviour
  its document leaves out may change without notice. The State Your
  Compatibility Policy practice covers what can change from one release
  to the next.
- The Add Automated Checks and Keep a Vocabulary practices are reworded,
  and each opens by defining its subject. This is a trial of a plainer
  style for Igata's documentation. No requirement or recommendation
  changes in meaning or number.

## 0.5.0 - 2026-12-23

### Added

- The Add Automated Checks practice, for the automated checks that a
  project runs on each change, and the mechanisms that prevent them from
  being bypassed.
- The Test Your Product practice, for the tests of a project's product,
  and what each kind of test establishes.

### Changed

- Each practice has a new name, which says what to do. The files in
  `docs/practices/` are renamed to match. No requirement or
  recommendation changes in meaning. Links to the practices on main and
  on the documentation site have changed. Links at an earlier release's
  tag still work; when a project moves them to this release, they take
  the new file names. The new names are:
  - Practices is now State Your Development Practices.
  - Documentation is now Define Documentation Conventions.
  - Purpose is now State Your Purpose.
  - Product is now Define Your Product.
  - Behaviour is now Describe Product Behaviour.
  - Principles is now State Your Principles.
  - Vocabulary is now Keep a Vocabulary.
  - Agent boot sequence is now Define an Agent Boot Sequence.
  - Release is now Document Your Release Process.
  - Changelog is now Keep a Changelog.

## 0.4.0 - 2026-12-23

### Changed

- The Vocabulary practice lets a vocabulary refer as a whole to a
  document that defines some of the project's concepts, if that document
  marks each term where it defines it. The terms then need no entries of
  their own.

## 0.3.0 - 2026-12-23

### Added

- The Agent boot sequence practice, for the steps that ground a coding
  agent in a project, at the start of each session and after its context
  is compacted.
- A documentation site, at <https://alimanfoo.github.io/igata/>, which
  shows the latest release.

### Changed

- Disciplines are now called techniques, and have moved to
  `docs/techniques/`. Their instructions are unchanged. Links to them on
  main have changed; links at a release tag still work.
- The first page of the documentation says what Igata is, and what
  practices and techniques are.

### Removed

- The Documentation practice's recommendation 4, to direct coding agents
  to read the developer documentation in full before they start work.
  The Agent boot sequence practice's recommendation 2, to read the
  maintained developer documentation in full, takes its place.

## 0.2.0 - 2026-12-22

### Added

- This changelog.
- The Behaviour practice, for the behaviour that a project intends its
  product to have.
- The Changelog practice, for the record of changes that a project's
  users would notice.
- Disciplines, a second kind of guidance, applied at the moments they
  serve rather than adopted: Meditation on principles, One-piece flow
  and Refinement.

### Changed

- Requirements and recommendations are written as imperatives. No
  requirement changes in meaning or number.
- The Release practice gains requirement 3, for projects that keep a
  changelog.
- Practices have moved to `docs/practices/`, and disciplines to
  `docs/disciplines/`. Links to them on main have changed; links at a
  release tag still work.

## 0.1.0 - 2026-12-21

### Added

- The practices Practices, Documentation, Purpose, Product, Principles,
  Vocabulary and Release.
