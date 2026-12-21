## Biplab Das

Backend engineer. I mostly write Rust and Python. Most of my side work is about failures that don't show up in
normal tests: jobs that run twice or never, messages lost when a broker restarts, files that read back wrong
without an error.

### What I'm working on

- [**queue-chaos**](https://github.com/biplabku/queue-chaos): kills workers, restarts the broker, cuts the network
  or fills the disk while a job queue is running, then checks every job's history for lost, duplicated or
  overlapping runs. I've run it against 18 libraries so far
  ([results](https://github.com/biplabku/queue-chaos/blob/main/docs/GUARANTEES.md)).
- [**queue-lint**](https://github.com/biplabku/queue-lint): static checks for Celery, RQ, Agenda and apalis setups,
  based on what queue-chaos found.
- Python type checkers: I take the regression tests that mypy, pyrefly and ty added when they fixed a bug, and run
  them on the other checkers. When one still gets it wrong, I cut it down and report it. That's where my recent
  issues on mypy, pyrefly, ty and zuban come from.

### Fixes that landed

- graphile-worker: retry database calls cut off by a Postgres restart
  ([#669](https://github.com/graphile/worker/pull/669)), and wait for job outcomes before shutdown
  ([#670](https://github.com/graphile/worker/pull/670))
- Sidekiq: refuse to start with a shutdown timeout under 3 s, which could lose a job
  ([#7130](https://github.com/sidekiq/sidekiq/pull/7130))
- fastparquet: three decoding fixes where data came back wrong without an error
  ([#1003](https://github.com/dask/fastparquet/pull/1003), [#1005](https://github.com/dask/fastparquet/pull/1005),
  [#1006](https://github.com/dask/fastparquet/pull/1006))
- apalis-redis: reconnect example ([#128](https://github.com/apalis-dev/apalis-redis/pull/128))
- pyrefly: unpacked tuples in `except` clauses ([#5804](https://github.com/pyrefly-org/pyrefly/pull/5804))

Bugs I reported that maintainers fixed: a double run in Agenda
([#1824](https://github.com/agenda/agenda/issues/1824)), and a DuckDB Parquet writer bug
([#30106](https://github.com/duckdb/duckdb/pull/30106)) after I posted cross-reader results on
[#27454](https://github.com/duckdb/duckdb/issues/27454).

### Rust crates

- [asyncq](https://github.com/biplabku/asyncq): background jobs on Redis or Postgres, with cron and an in-memory
  backend for tests
- [axum-problem](https://github.com/biplabku/axum-problem): RFC 9457 problem-details responses for axum
- [tokio-sse-llm](https://github.com/biplabku/tokio-sse-llm): parser for the server-sent event streams LLM APIs use
