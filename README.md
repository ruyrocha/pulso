# pulso

Check the pulse of everything :)

## What?

`pulso` is a Prometheus-compatible monitoring server in Go, using only the
standard library. It scrapes targets in the Prometheus and OpenMetrics text
formats, accepts remote write, stores samples in its own time-series
database, answers PromQL through the Prometheus HTTP API, and evaluates
recording and alerting rules. Grafana connects to it as if it were
Prometheus.

## Why?

Prometheus defines how most of the industry monitors software. `pulso` is a
second implementation, built to be graded by the same tools that grade
Prometheus-compatible systems, and to see how far a compressed storage engine
written from scratch can go.

## Hardcore feature

A storage engine and a query engine, both from scratch:

- A time-series database with Gorilla-style compression (delta-of-delta
  timestamps, XOR-encoded values), a write-ahead log, head blocks, compaction
  and retention
- Ingestion of a million samples per second across 10 million active series,
  including samples that arrive out of order within a window
- An inverted index for label matchers, including regular expressions
- A PromQL engine with Prometheus's exact semantics: staleness, lookback,
  `rate` extrapolation, subqueries, and native histograms

## Verifiable

- The official PromQL compliance tester (from the Prometheus compliance
  repository) reports 100% for `pulso`.
- The test scripts from Prometheus's own PromQL test data pass when run
  against `pulso`'s engine.
- Grafana's Prometheus data source works with `pulso` unchanged.
- A published benchmark shows a million samples per second ingested across 10
  million series, with out-of-order samples, on one machine, and the numbers
  are rerun in CI.
- Killing the process at random points during ingestion and compaction loses
  no sample acknowledged by remote write.

## Scope

About 6 weeks: scraping and remote write; WAL and head block; compression and
blocks; index and compaction; PromQL engine; rules, HTTP API and benchmarks.
