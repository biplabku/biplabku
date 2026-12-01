## Biplab Das

Software engineer in Redmond. These days I mostly work on one question: what happens to a background job when its
worker crashes, a deploy stops it, or the broker restarts? I test job queues under those faults, write up what I
find, and send the bugs upstream.

### queue-chaos

[**queue-chaos**](https://github.com/biplabku/queue-chaos) is a fault injector and checker for job queues. It runs
your real worker code against a real broker, kills, pauses and terminates workers, restarts the broker, cuts the
network or fills the disk, and then checks every job's history for lost, duplicated or overlapping runs. Any queue
can plug in through a small adapter that prints `START`/`END` lines, and it runs in CI as a GitHub Action.

I've used it on 18 libraries in Python, Ruby, JavaScript, Go, Elixir and Rust: Sidekiq, Celery, BullMQ, RQ, Dramatiq,
Huey, Resque, arq, Asynq, Faktory, Agenda, apalis, River, Oban, pg-boss, GoodJob, Solid Queue and Graphile Worker.

What came out of it so far:

- Sidekiq: a job pushed back at shutdown could be lost when `-t` was under 3 s
  ([#7129](https://github.com/sidekiq/sidekiq/issues/7129)). My fix to refuse such timeouts was merged
  ([#7130](https://github.com/sidekiq/sidekiq/pull/7130)).
- kombu (Celery's Redis transport): A/B partition runs for
  [#2831](https://github.com/celery/kombu/pull/2831), the fix for a message-loss issue open since 2014
  ([#305](https://github.com/celery/kombu/issues/305)). 9 of 1,800 jobs lost on main, 0 with the PR. Merged.
- Reported, with standalone repros: [apalis-redis#127](https://github.com/apalis-dev/apalis-redis/issues/127),
  [apalis#832](https://github.com/apalis-dev/apalis/issues/832),
  [dramatiq#925](https://github.com/Bogdanp/dramatiq/issues/925),
  [graphile/worker#662](https://github.com/graphile/worker/issues/662),
  [#663](https://github.com/graphile/worker/issues/663),
  [good_job#1927](https://github.com/bensheldon/good_job/issues/1927),
  [solid_queue#842](https://github.com/rails/solid_queue/issues/842),
  [agenda#1824](https://github.com/agenda/agenda/issues/1824).

A few things the runs showed (full table in
[GUARANTEES.md](https://github.com/biplabku/queue-chaos/blob/main/docs/GUARANTEES.md)):

- The biggest losses came from workers that exit on a short broker outage and never come back. Without a
  supervisor, Resque lost 1,392 of 1,800 jobs in three runs with
  broker restarts.
- Sidekiq's open-source fetcher, Huey and Resque drop the jobs that were running when a worker is killed. That is by
  design, but only some of them say so in their docs.
- Asynq, Faktory, River, Oban and pg-boss lost no jobs under worker kills, pauses, graceful shutdowns, broker
  restarts or network partitions.

All the numbers, including the results I had to retract, are in the repo's
[FINDINGS.md](https://github.com/biplabku/queue-chaos/blob/main/FINDINGS.md).

### Rust crates

- [asyncq](https://github.com/biplabku/asyncq): background jobs for Rust with Redis and Postgres backends,
  `#[derive(Job)]`, built-in cron and zero-infra testing. queue-chaos started as its test harness.
- [axum-problem](https://github.com/biplabku/axum-problem): RFC 9457 problem details for axum via
  `#[derive(AxumProblem)]`.
- [tokio-sse-llm](https://github.com/biplabku/tokio-sse-llm): a small SSE parser for streaming LLM APIs.

### Other open source

- [pyrefly](https://github.com/pyrefly-org/pyrefly): a fix for unpacked tuples in `except` clauses
  ([#5804](https://github.com/pyrefly-org/pyrefly/pull/5804), open).
- apalis: a reconnect example ([apalis-redis#128](https://github.com/apalis-dev/apalis-redis/pull/128)) and a guide
  on surviving backend restarts ([website#30](https://github.com/apalis-dev/website/pull/30)).
