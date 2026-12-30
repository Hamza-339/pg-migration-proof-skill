# Auto-rewrite only single-file-safe cases; explain the rest

Each dangerous case is classified `single-file-safe` or `expand-contract`. The numbered catalogue these cases refer to is [`docs/dangerous-cases.md`](../dangerous-cases.md). Only `single-file-safe` cases (e.g. `CREATE INDEX` → `CREATE INDEX CONCURRENTLY`, constraint `NOT VALID` + `VALIDATE`) get an auto-generated `<name>.safe.sql` that the harness reruns to prove the fix. For `expand-contract` cases (column type change, `NOT NULL` backfill, volatile-default backfill, and the retry half of the lock-queue case) the skill reports BLOCKS and prints the staged expand-and-contract playbook instead of fabricating a single-file rewrite.

## Why

Some safe patterns genuinely cannot live in one migration: they need multiple deploys and often application changes (dual-writing, backfilling in batches, switching reads). Emitting a single `.safe.sql` for these would be a lie — it would either still block or silently change behaviour. A rerun that "proves" such a rewrite would be proving the wrong thing. Honestly refusing to auto-rewrite, and explaining the real steps, is more useful than a fake green checkmark.

## Consequences

- The report has two shapes: a before/after re-proof (single-file-safe) and a BLOCKS-with-playbook (expand-contract). The integration tests assert the category, not a specific rewrite, for expand-contract cases.
