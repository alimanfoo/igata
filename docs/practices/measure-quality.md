# Measure Quality

## Requirements

1. Keep a quality standard: one document that defines quality metrics to
   suit the type of product, following current best practice for that
   type.
2. Choose metrics that are repeatable: measuring the same version of the
   product again, under the same conditions, gives much the same result.
3. For each metric, state in the quality standard how it is measured,
   what its target is, and where its measurements are recorded. State
   when or how often it is measured.
4. Record each measurement, with its date and the commit that was
   measured.

A quality that can be judged but not measured repeatably is better
audited, as in the [Audit the Project](audit-the-project.md) practice.

## Recommendations

1. Keep the quality standard at `docs/development/quality-standard.md`.
   If a metric is not measured automatically, state when it is measured
   in the [maintenance schedule](schedule-routine-maintenance.md).
2. Consider metrics such as:
    - Tests: branch coverage, and mutation score.
    - Maintainability: cyclomatic complexity, and the proportion of
      duplicated code.
    - Performance: response time, and memory use.
3. Keep an overview of the latest measurements at
   `docs/development/quality-measurements.md`, with the date and commit
   of each, and a link to any that is recorded elsewhere. Update it
   regularly.
4. If a metric does not meet its target, keep an issue open for it.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
- JCGM 200:2012, _International vocabulary of metrology_: measurement
  repeatability.
