# pg-migration-proof

A skill that empirically proves whether a Postgres migration blocks writes, by running it against a throwaway database under simulated traffic rather than reasoning about it.

## Language

**Migration**:
A plain `.sql` file of one or more DDL statements that the user intends to run against a production database. The subject under test.
_Avoid_: Schema change, patch

**Throwaway database**:
A disposable Postgres 16 instance started in Docker solely to test one migration, then destroyed. Never a real or shared database.
_Avoid_: Test DB, sandbox

**Writer**:
The component that holds traffic against the target table — a steady stream of committed writes — so that blocking becomes observable as a gap between commits.
_Avoid_: Load generator, client

**Target table**:
The table a migration operates on, which the writer hammers. Identified from the migration's SQL.

**Write stall**:
A period during which the writer's committed writes stop making progress because the migration is holding a lock the writer needs. Measured as the longest gap between consecutive committed writes.
_Avoid_: Downtime, pause, freeze

**Baseline latency**:
The writer's normal commit latency, measured before the migration runs, used as the reference against which a write stall is judged.

**Verdict**:
The skill's single judgement on a migration, always one of SAFE, BLOCKS, or FAILED.

**SAFE**:
Verdict: the writer kept making progress throughout — no write stall exceeded the threshold over baseline.

**BLOCKS**:
Verdict: the migration held a lock long enough that the writer stalled past the threshold. Traffic would have been blocked in production.

**FAILED**:
Verdict: the migration did not complete — Postgres rejected a statement (e.g. `ADD COLUMN NOT NULL` with no default on a non-empty table) or errored. Distinct from BLOCKS: nothing stalled; the change simply cannot run as written.

**Dangerous case**:
One of the catalogued migration patterns known to block writes (or fail), each paired with the safe pattern that achieves the same end without a write stall.

**Safe pattern**:
The rewritten form of a dangerous case that reaches the same schema state without holding a blocking lock — e.g. `CREATE INDEX CONCURRENTLY` in place of `CREATE INDEX`.

**Transaction mode**:
How the harness runs the migration file: *autocommit* (each statement commits on its own) or *single transaction* (the whole file wrapped in one `BEGIN`/`COMMIT`, as many migration runners do). The mode changes locking behaviour and is always stated in the report.

**Single-file-safe**:
A dangerous case whose safe pattern fits in one rewritten `.sql` file (e.g. `CREATE INDEX CONCURRENTLY`). Only these get an auto-generated `<name>.safe.sql`.

**Expand and contract**:
A dangerous case whose safe pattern cannot live in one migration — it needs several deploys and often application changes (e.g. changing a column's type: add new column, backfill, switch reads/writes, drop old). For these the skill reports BLOCKS and explains the staged steps rather than fabricating a single-file rewrite.
_Avoid_: Parallel change, multi-step migration

**Lock queue**:
The line of statements waiting on a lock. When a long-running transaction holds a lock on the target table, even fast DDL queues behind it — and all writer traffic queues behind *that*, so a harmless-looking statement stalls everything. A `lock_timeout` bounds how long a statement will wait before giving up rather than blocking the queue.
_Avoid_: Lock pile-up, lock wait
