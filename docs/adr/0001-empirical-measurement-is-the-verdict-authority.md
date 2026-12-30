# Empirical measurement is the authority for the verdict

The SAFE / BLOCKS / FAILED verdict is decided **only** by what the writer actually observes against a throwaway Postgres 16 database under simulated traffic — never by static analysis of the SQL. We parse the SQL (via `libpg-query@pg16`) solely to identify the target table and to map a blocking statement to a known dangerous case so we can propose a rewrite; the parser's opinion never produces or overrides a verdict.

## Why

A migration's blocking behaviour depends on data volume, Postgres version, lock queue state, and transaction mode — none of which static analysis sees reliably. Rules-based linters produce false confidence ("looks fine") and false alarms. Running it for real is the whole point: the tool *proves* the answer rather than guessing it.

## Consequences

- The harness must seed enough rows (default ~500k) that a blocking operation takes measurable time; too few rows can make a genuinely blocking migration read as SAFE. This is an inherent limitation of empirical testing and is stated in the report alongside the row count.
- The verdict is only as good as the simulated workload; the writer's `UPDATE`-by-random-id loop is a deliberate stand-in for production traffic, not a replica of it.
