# Changelog

What has changed in each release of Igata.

## Unreleased

### Added

- The Schedule Routine Maintenance practice: list in one document the
  work that a project has to do repeatedly, when each task is done and
  who or what starts it, and make sure that anyone can find out when it
  was last done.

### Changed

- The Audit the Project practice still requires a project to state when
  each audit is conducted, but not in the audit programme. It recommends
  the maintenance schedule instead. It asks who or what starts each
  audit, rather than who decides to start it.
- The Measure Quality practice still requires a project to state when
  each metric is measured, but not in the quality standard. It
  recommends the maintenance schedule for a metric that is not measured
  automatically.

## 0.9.0 - 2027-01-01

### Added

- The Triage Issues practice: define the outcomes that triage can give
  an issue and the criteria by which issues are judged, and let no
  coding agent give an issue an outcome without a person's agreement.

### Changed

- The Keep a Pull Request Review Guide practice recommends that a
  reviewer ask whether anything that a change leaves unused has been
  removed, as well as whatever the change replaces.
- The Keep a Vocabulary practice requires a project to instruct coding
  agents to add or change a term only with a person's agreement.
- The Define Documentation Conventions practice recommends automated
  checks that enforce the conventions.
- The Keep a Navigation Index practice recommends a commit hook that
  updates the index.
- Nine practices have new names, without the word "Your":
    - State Your Development Practices is now State Development
      Practices.
    - State Your Purpose is now State the Purpose.
    - Define Your Product is now Define the Product.
    - State Your Principles is now State Principles.
    - Document Your Release Process is now Document the Release Process.
    - Test Your Product is now Test the Product.
    - Audit Your Project is now Audit the Project.
    - Document Your Architecture is now Document the Architecture.
    - State Your Compatibility Policy is now State a Compatibility
      Policy.

## 0.8.0 - 2026-12-31

### Added

- The Audit Your Project practice: define a programme of audits that
  examine the whole project, give each one written instructions, and
  record its findings and what was decided about each.
- The Keep a Coding Style Guide practice: state in one guide the
  project's conventions for writing code, base the guide on any
  established one for the language, and instruct coding agents to follow
  it.

### Changed

- The Measure Quality practice:
    - requires metrics that are repeatable, and leaves what can only be
      judged to the Audit Your Project practice.
    - requires the quality standard to state where each metric's
      measurements are recorded, and when or how often they are taken.
      It no longer recommends measuring before each release.
    - requires each measurement to be recorded with its date and commit,
      and recommends an overview of the latest ones.
    - suggests some metrics to consider.

## 0.7.0 - 2026-12-30

### Added

- The Define Pull Request Conventions practice: keep a template for pull
  requests, state the project's conventions for them in one document,
  and let no coding agent merge one to the default branch without a
  person's authorisation.
- The Keep a Pull Request Review Guide practice: state in one document
  what a reviewer should look for in a pull request, for coding agents
  to follow when they review one.

### Changed

- The Use Issue Types and Templates practice no longer requires a type
  or a template for a sub-issue, because those of its parent issue cover
  it.
- The Measure Quality practice now calls its documents the quality
  standard and the quality measurements, and recommends file names to
  match: `quality-standard.md` and `quality-measurements.md`, in place
  of `quality.md` and `measurements.md`.

### Removed

- The State Your Principles practice's requirement 2, to say when a
  change departs from a principle, and why. Principles are general, and
  are weighed against each other, so it is seldom clear that a change
  departs from one.

### Fixed

- The documentation site gives each recommendation its right number
  where one has a list of its own. In 0.6.0, it numbered those of Use
  Issue Types and Templates from 1 to 12, when there are 6.

## 0.6.0 - 2026-12-28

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

- The practices are reworded in a new style, and use established
  technical terms where they had paraphrased them. The rewording changes
  no requirement or recommendation in meaning or number.
- The Refinement technique is now called Reflection, and has moved to
  `docs/techniques/reflection.md`. Its instructions now say that it
  repeats: after each change, the agent looks back at the whole of the
  work again, and it stops only when no change would give more than it
  takes away. Links to it on main have changed; links at a release tag
  still work.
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

### Removed

- The practices and techniques no longer have a Rationale section, and
  the practices no longer have an opening paragraph. No requirement,
  recommendation or instruction changes.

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
