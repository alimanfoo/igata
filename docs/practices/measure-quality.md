# Measure Quality

A quality metric measures some attribute of a product, such as its
reliability or performance, and expresses it as a number. This practice
concerns how a project measures the quality of its product.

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

Quality metrics show people and coding agents where the product is good
enough, and what needs to improve. Each metric needs a target, since
without one whoever does the work has to judge what is good enough. It
also needs a measurement method, so that the results can be compared;
the startup time of a program, for example, depends on the machine, and
on whether it is a cold or a warm start.

Because reviewers look at one change at a time, they may not raise a
regression that is minor. Several minor regressions can add up, however,
and comparing each measurement with the previous one is a way to find
them.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
