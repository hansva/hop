# Native Spark: every transform on several partitions

One test per transform: does the native Spark engine give the same rows as the local engine when
the transform runs on several partitions?

- `<test>.hpl` reads a small orders file with edge cases (nulls in every column, empty strings,
  zero and negative numbers, unicode, dates at the edges), runs the transform and writes every leaf
  with a Text file output, one file per partition.
- `main-<test>.hwf` runs it with the `spark-local` run configuration: Spark `local[4]`, and
  *Source partitions* 4, so the rows of every source are spread over 4 partitions and each
  transform runs in 4 tasks.
- `<test>-validation.hpl` reads the files back, every field as text; its unit test compares them,
  sorted, with the golden data set: what the local engine writes for the same pipeline.

The transform settings come from the benchmark suites in `hop-infra-tests/benchmarks`, which
cover almost every transform that needs no external system. The project is generated there with
`spark_its.py` (`data`, `build`, `golden`); the golden step runs the suite through this runner with
`spark-local` pointing at the local engine, so the paths, locale and settings are the same as in
the real run.

## Running

```
./run-tests-docker.sh PROJECT_NAME=spark-native-transforms INCLUDE_DISABLED=true
```

`HOP_IT_PER_TEST_JVM=true` runs every test in a JVM of its own: a transform that hangs then only
costs its own test.

## Group By

`1000`–`1003` are written by hand rather than taken from a benchmark: every one of the 23
aggregation types of Group By with a grouping field and without, all rows with a line number per
group and the cumulative and moving aggregates, and the one result row an empty input gives. The
input is sorted on the grouping field and the order id, so the order within a group, which first,
last, the concatenations and the running aggregates depend on, is the same on both engines.

## Not in this suite

Refused by the engine, with the reason it gives (checked by `HopPipelineMetaToSparkConverterTest`):
Unique rows (HashSet), Mask fields, Join rows, Blocking until transforms finish, error
hops (Data validator with an error hop), rows distributed round robin over several hops.

Left out: Avro input, encode and decode (the leaf carries an Avro Record field, which a text file
cannot hold), Metadata input (lists this project's own metadata), Plugin catalog (lists the
installed plugins) and Get subfolders (lists the project folder, which gains output folders while
the tests run).

## Known differences

The project is disabled (`disabled.txt`) until these are decided or fixed.

Work per partition, so the result differs from one stream: Add sequence, Add value fields changing
sequence, Sample rows, Identify last row, Blocking transform (pass the last row), Flattener, Text
chunker, Closure generator, Metadata structure of stream (once per partition), Unique rows (sorted)
(only neighbouring duplicates). Writers of one file that every partition opens: Surefire report
output, Microsoft Access output (fails now and then).

The engine uses the row layout a transform declares, the local engine the metadata the rows carry:
Select values (metadata), Pipeline executor, Metadata injection (date format of the result), XSLT
(a null number becomes NaN), Concatenate with lazy input.

Engine work: XML join (the declared layout differs from what it writes), Multi-mapping (runs its
mapping with threads of its own inside a single-threaded mini-pipeline, and its output is lost).
