# Measure Quality

## Requirements

1. Keep a quality standard: one document that defines quality metrics to
   suit the type of product, following current best practice for that
   type. For each metric, state how it is measured and what its target
   is.
2. Choose metrics that are repeatable: measuring the same version of the
   product again gives much the same result.
3. Take measurements regularly, and state when.
4. Record the latest quality measurements.

A quality that can be judged but not measured repeatably is better
audited, as in the [Audit Your Project](audit-your-project.md) practice.

## Recommendations

1. Keep the quality standard at `docs/development/quality-standard.md`,
   and the quality measurements at
   `docs/development/quality-measurements.md`.
2. Consider metrics such as:
    - Tests: branch coverage, and mutation score.
    - Maintainability: cyclomatic complexity, and the proportion of
      duplicated code.
    - Performance: response time, and memory use.
3. If a metric does not meet its target, keep an issue open for it.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
- JCGM 200:2012, _International vocabulary of metrology_: measurement
  repeatability.
