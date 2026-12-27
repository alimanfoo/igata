# Measure Quality

A quality metric is a quantitative measure of a quality attribute of a
product, such as its reliability or performance. This practice concerns
how a project measures the quality of its product.

## Requirements

1. Define quality metrics that suit the type of product, following
   current best practice for that type, and keep the definitions in one
   document. For each metric, state how it is measured and what its
   target is.
2. State when the metrics are measured.
3. Record the latest measurements.

## Recommendations

1. Keep the definitions in `docs/development/quality.md`, and the latest
   measurements in `docs/development/measurements.md`.
2. Measure the product at least before each release.
3. If a metric does not meet its target, keep an issue open for it.

## Rationale

Quality metrics, each with a target, show people and coding agents where
the product is good enough, and what needs to improve.

If no target is stated, whoever does the work has to judge what is good
enough. If the measurement method is not stated, the same metric may be
measured in different ways, and the results cannot then be compared. The
startup time of a program, for example, depends on the machine, and on
whether it is a cold or a warm start.

Reviewers look at one change at a time, and a regression in a single
change may be too minor to raise. Small regressions can therefore
accumulate over many changes. Comparing each measurement with the
previous one is a way to find them.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
