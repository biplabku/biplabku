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
([results](https://github.com/biplabku/queue-chaos/blob/main/docs/GUARANTEES.md)). Fixed upstream so far:

- **graphile-worker**: the worker exited when Postgres restarted, and jobs aborted during graceful shutdown stayed
  locked ([#662](https://github.com/graphile/worker/issues/662), [#663](https://github.com/graphile/worker/issues/663)).
  My fixes were merged: retry database calls cut off by a restart
  ([#669](https://github.com/graphile/worker/pull/669)) and wait for unbatched job outcomes before shutdown
  ([#670](https://github.com/graphile/worker/pull/670)).
- **Sidekiq**: could lose a job at shutdown when `-t` was under 3 s
  ([#7129](https://github.com/sidekiq/sidekiq/issues/7129)); my fix to refuse such timeouts was merged
  ([#7130](https://github.com/sidekiq/sidekiq/pull/7130)).
- **kombu**: A/B partition data for the fix of a message-loss issue open since 2014
  ([#305](https://github.com/celery/kombu/issues/305), fix [#2831](https://github.com/celery/kombu/pull/2831),
  merged): 9 of 1,800 jobs lost on main, 0 with the fix.
- **Agenda**: a job could run twice after waiting in the local queue
  ([#1824](https://github.com/agenda/agenda/issues/1824)); confirmed and fixed by the maintainer in 6.2.9.

[**queue-lint**](https://github.com/biplabku/queue-lint) turns these findings into static checks for Celery, RQ,
Agenda and apalis code. In a seeded sample of open-source apps, with matches checked by hand, 9 of 93
Celery apps pin kombu 5.7.0, where the worker exits when Redis restarts
([celery#11054](https://github.com/celery/celery/issues/11054))
([protocol and data](https://github.com/biplabku/queue-lint/tree/main/study)).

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

### Open right now

Pull requests waiting for review:

- [graphile/worker#681](https://github.com/graphile/worker/pull/681): a CI test that cuts the worker's database
  connection while jobs run. On the upstream CI it already found two more gaps (a Windows `ECONNABORTED` that isn't
  retried, and a lost `get_job` reply); deciding with the maintainer how to handle them.
- [node-postgres#3893](https://github.com/brianc/node-postgres/pull/3893): give the "Connection terminated
  unexpectedly" error a stable `code`, so clients like graphile-worker don't have to match on the message.
- [dramatiq#928](https://github.com/Bogdanp/dramatiq/pull/928): requeue messages stranded in the Redis ack set
  after a broker restart (fixes [#925](https://github.com/Bogdanp/dramatiq/issues/925)).
- [good_job#1947](https://github.com/bensheldon/good_job/pull/1947): document that a database restart releases
  advisory job locks (from [#1927](https://github.com/bensheldon/good_job/issues/1927)).
- [fastparquet#1012](https://github.com/dask/fastparquet/pull/1012): regression tests for `DELTA_BINARY_PACKED`
  bit widths.
- [pyrefly#5910](https://github.com/pyrefly-org/pyrefly/pull/5910): keep a bare `TypeVarTuple` when unpacking
  prefixed tuples in calls (fixes #5808).
- [apalis-redis#128](https://github.com/apalis-dev/apalis-redis/pull/128) and
  [apalis website#30](https://github.com/apalis-dev/website/pull/30): a reconnect example and a short guide on
  staying up when the backend restarts (from [apalis-redis#127](https://github.com/apalis-dev/apalis-redis/issues/127)).

Issues reported with standalone repros, still open:

- [solid_queue#842](https://github.com/rails/solid_queue/issues/842): in async mode, a replaced worker releases
  jobs it is still running.
- [good_job#1927](https://github.com/bensheldon/good_job/issues/1927): running jobs picked up a second time after a
  Postgres restart.
- [apalis-postgres#141](https://github.com/apalis-dev/apalis-postgres/issues/141): a task re-enqueued as orphaned
  and run again while its worker is alive (first filed as [apalis#832](https://github.com/apalis-dev/apalis/issues/832)).
- [pytorch#207712](https://github.com/pytorch/pytorch/issues/207712): DataLoader process never exits after a
  timeout if a stuck worker survives.
- [duckdb#29626](https://github.com/duckdb/duckdb/issues/29626) (maintainer fix in review:
  [#29644](https://github.com/duckdb/duckdb/pull/29644)),
  [polars#31243](https://github.com/pola-rs/polars/issues/31243),
  [parquet-java#4008](https://github.com/apache/parquet-java/issues/4008): Parquet reader crashes and internal
  errors on files from apache/parquet-testing.

### Other contributions

- [pyrefly](https://github.com/pyrefly-org/pyrefly), Meta's Python type checker: handle unpacked tuples in
  `except` clauses ([#5804](https://github.com/pyrefly-org/pyrefly/pull/5804), landed).

### Libraries (Rust)

- [asyncq](https://github.com/biplabku/asyncq): background jobs with Redis and Postgres backends,
  `#[derive(Job)]`, built-in cron and zero-infra testing.
- [axum-problem](https://github.com/biplabku/axum-problem): RFC 9457 problem-details error responses for axum via
  `#[derive(AxumProblem)]`.
- [tokio-sse-llm](https://github.com/biplabku/tokio-sse-llm): a zero-dependency parser for the server-sent event
  streams that LLM APIs (OpenAI, Anthropic, Ollama) use for token streaming.
