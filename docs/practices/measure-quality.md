# Measure Quality

This practice concerns the quality of a project's product, and how it is
measured.

## Requirements

1. Define, in one document, quality metrics that suit the type of
   product, following current best practice for that type. For each,
   state how it is measured, and its target.
2. State when the metrics are measured.
3. Record the latest measurements.

## Recommendations

1. Keep the definitions at `docs/development/quality.md`, and the latest
   measurements at `docs/development/measurements.md`.
2. Measure at least before each release.
3. Keep an issue open for each metric that does not meet its target.

## Rationale

A coding agent counts its work done once it is plausible. Without a
stated target, each session applies its own judgement of what is good
enough. Without a stated measurement method, results vary between
sessions and cannot be compared. Review considers one change at a time,
and small regressions accumulate across changes, each too minor to
raise. Regular measurement reveals their cumulative effect.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
