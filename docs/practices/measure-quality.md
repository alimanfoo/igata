# Measure Quality

A quality metric expresses some attribute of a product as a number. For
reliability, the metric might be the proportion of requests that fail;
for performance, it might be the time that a program takes to start.
This practice concerns how a project measures the quality of its
product.

## Requirements

1. Choose quality metrics that are appropriate to the type of product,
   following current best practice for that type. Define them in a
   single document, giving the measurement method and the target for
   each.
2. Say when the measurements are to be made.
3. Keep a record of the most recent measurements.

## Recommendations

1. Put the definitions in `docs/development/quality.md`, and the record
   of measurements in `docs/development/measurements.md`.
2. Measure the product before each release, if not more often.
3. If a metric does not meet its target, open an issue for it, and leave
   the issue open until the target is met.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
