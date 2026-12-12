## Biplab Das

Software engineer in Redmond working on backend and distributed systems. I care about the parts that break
quietly: jobs that run twice or never, messages lost in a restart, APIs that fail in unhelpful ways. I write mostly
Rust and Python, and I'd rather test a system under real faults than trust its docs.

### Reliability of job queues and distributed systems

[**queue-chaos**](https://github.com/biplabku/queue-chaos) is a fault injector and checker for background job
queues. It runs your real worker code against a real broker, kills or pauses workers, restarts the broker, cuts the
network or fills the disk, then checks every job's history for lost, duplicated or overlapping runs. It plugs into
any queue through a small adapter and runs in CI as a GitHub Action.

I've run it against 18 libraries in six languages, including Sidekiq, Celery, BullMQ, RQ, River, Oban and GoodJob
([results](https://github.com/biplabku/queue-chaos/blob/main/docs/GUARANTEES.md)). Some of what came out:

- Sidekiq could lose a job at shutdown when `-t` was under 3 s
  ([#7129](https://github.com/sidekiq/sidekiq/issues/7129)); my fix to refuse such timeouts was merged
  ([#7130](https://github.com/sidekiq/sidekiq/pull/7130)).
- A/B partition data for kombu's fix of a message-loss issue open since 2014
  ([#305](https://github.com/celery/kombu/issues/305), fix [#2831](https://github.com/celery/kombu/pull/2831),
  merged): 9 of 1,800 jobs lost on main, 0 with the fix.
- Reported with standalone repros: [apalis-redis#127](https://github.com/apalis-dev/apalis-redis/issues/127),
  [apalis#832](https://github.com/apalis-dev/apalis/issues/832),
  [dramatiq#925](https://github.com/Bogdanp/dramatiq/issues/925),
  [graphile/worker#662](https://github.com/graphile/worker/issues/662),
  [#663](https://github.com/graphile/worker/issues/663),
  [good_job#1927](https://github.com/bensheldon/good_job/issues/1927),
  [solid_queue#842](https://github.com/rails/solid_queue/issues/842),
  [agenda#1824](https://github.com/agenda/agenda/issues/1824).

### Correctness of Parquet readers

parquet-diff writes the same data with different encodings and page versions, reads it back with fastparquet,
pyarrow, arrow-rs, DuckDB and Polars, and flags any reader that disagrees with the others. Some of what came out:

- fastparquet returned wrong values, without an error, for several encodings. My fixes are merged:
  INT64 `DELTA_BINARY_PACKED` in v2 pages, which also fixed wide bit widths crashing
  ([#1003](https://github.com/dask/fastparquet/pull/1003)), nullable multi-page v2 data
  ([#1005](https://github.com/dask/fastparquet/pull/1005)) and RLE booleans
  ([#1006](https://github.com/dask/fastparquet/pull/1006)).
- DuckDB wrote `DELTA_BINARY_PACKED` INT32 columns that other readers decoded as wrong values. I reported the
  cross-reader results on [duckdb#27454](https://github.com/duckdb/duckdb/issues/27454), and DuckDB fixed it in
  [#30106](https://github.com/duckdb/duckdb/pull/30106).
  hyparquet added a matching reader fix ([#221](https://github.com/hyparam/hyparquet/pull/221)).
- Reported with repros: [duckdb#29626](https://github.com/duckdb/duckdb/issues/29626),
  [polars#31243](https://github.com/pola-rs/polars/issues/31243),
  [parquet-java#4008](https://github.com/apache/parquet-java/issues/4008).

### Backend libraries (Rust)

- [asyncq](https://github.com/biplabku/asyncq): background jobs with Redis and Postgres backends,
  `#[derive(Job)]`, built-in cron and zero-infra testing.
- [axum-problem](https://github.com/biplabku/axum-problem): RFC 9457 problem-details error responses for axum via
  `#[derive(AxumProblem)]`.

### AI tooling

- [tokio-sse-llm](https://github.com/biplabku/tokio-sse-llm): a zero-dependency parser for the server-sent event
  streams that LLM APIs (OpenAI, Anthropic, Ollama) use for token streaming.

### Open source contributions

- [pyrefly](https://github.com/pyrefly-org/pyrefly), Meta's Python type checker: handle unpacked tuples in
  `except` clauses ([#5804](https://github.com/pyrefly-org/pyrefly/pull/5804), landed).
- [apalis](https://github.com/apalis-dev): a reconnect example
  ([apalis-redis#128](https://github.com/apalis-dev/apalis-redis/pull/128)) and a guide on surviving backend
  restarts ([website#30](https://github.com/apalis-dev/website/pull/30)).
