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

## Rationale

Once a metric has a target, anyone who works on the product, whether a
person or a coding agent, can see whether that aspect of the product is
good enough or needs more work. If there is no target, they have to use
their own judgement.

Two measurements can be compared only if they were made in the same way,
so the measurement method has to be stated as well. The startup time of
a program, for instance, depends on the machine, and is usually longer
for a cold start than for a warm one.

Measurements can also reveal regressions that are too gradual to be
noticed in review. A reviewer who sees that a change makes the program
start a few milliseconds more slowly may reasonably decide that it is
not worth raising, but after fifty such changes the difference is
considerable. Comparing each measurement with the previous one is a way
to find a gradual regression like this.

## Sources

- ISO/IEC 25010:2023: the product quality model.
- ISO/IEC 25023:2016: the measurement of product quality.
