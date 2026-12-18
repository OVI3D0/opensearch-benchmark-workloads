## otel_third_party: synthetic OTel logs and spans

Data and queries from the [observability-benchmark](https://github.com/Bit-Quill/observability-benchmark)
(tier S, seed 42): OpenTelemetry Demo telemetry amplified over 7 days (2026-01-01 to 2026-01-08 UTC).
Two indices:

| index | full corpus | small corpus (default) |
|---|---|---|
| `otel_third_party_logs` | 100,116,080 | 2,116,080 |
| `otel_third_party_spans` | 99,969,540 | 1,969,540 |

The small corpus is the last ~4 hours of data (parts 98+). Pass `full_corpus:true` for all parts.
Test mode uses the `-1k` files of the small corpus.

### Index bodies

`index/logs.json`, `index/spans.json`. Composite (parquet primary, lucene secondary) by default; pass
`parquet_enabled_index:false` for plain Lucene. Attribute maps use `disable_objects` (dotted keys are
flat fields). Logs sort on `@timestamp, service_name`; spans on `service_name, span_name, timestamp`.

### Queries

45 PPL queries in `operations/default.json`, `q00`–`q44`, from the benchmark's query catalog with
fixed literals (time windows end at 2026-01-08 00:00:00).

### Test procedures

* `otel-third-party` (default): create the indices, ingest, run the PPL queries.
* `otel-third-party-test`: the same with one iteration per query.
* `otel-third-party-ingest`: ingest only. `otel-third-party-ppl`: PPL queries only.

### Parameters

`full_corpus` (false), `corpus_base_url`, `bulk_size` (5000), `bulk_indexing_clients` (8),
`ingest_percentage` (100), `logs_index`, `spans_index`, `number_of_shards` (1),
`number_of_replicas` (0), `parquet_enabled_index` (true), `warmup_iterations` (10),
`test_iterations` (10), `target_throughput` (2), `search_clients` (1), and per query
`<query_name_with_underscores>_iterations` etc.

### License

Apache 2.0. See `THIRD-PARTY.txt`.
