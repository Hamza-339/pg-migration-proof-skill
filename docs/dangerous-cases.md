# Dangerous-case catalogue

The canonical, numbered list of the **dangerous cases** the skill catalogues — each a known migration pattern that blocks writes (or fails) paired with its **safe pattern**. This file is the source of truth for the case numbers: [ADR-0002](adr/0002-auto-rewrite-only-single-file-safe-cases.md) and the v1 spec (GitHub issue) reference cases by number against this table.

Each case is classified **single-file-safe** (its safe pattern fits one rewritten `.sql` file, so the harness emits a `<name>.safe.sql` and reruns it to prove the fix) or **expand-contract** (its safe pattern needs several deploys and often application changes, so the skill reports BLOCKS and prints the staged playbook rather than fabricating a single-file rewrite). See the GLOSSARY for both terms.

| # | Dangerous case | Safe pattern | Classification |
|---|---|---|---|
| 1 | `ADD COLUMN NOT NULL` without a default | — (cannot run as written on a non-empty table) | expand-contract; **FAILED** on a non-empty table |
| 2 | `ADD COLUMN` with a volatile default (table rewrite) | staged add + backfill | expand-contract |
| 3 | `ALTER COLUMN TYPE` (table rewrite) | staged new column + backfill + switch | expand-contract |
| 4 | `CREATE INDEX` without `CONCURRENTLY` | `CREATE INDEX CONCURRENTLY` | single-file-safe |
| 5 | `DROP INDEX` without `CONCURRENTLY` | `DROP INDEX CONCURRENTLY` | single-file-safe |
| 6 | `ADD FOREIGN KEY` | add `NOT VALID`, then `VALIDATE CONSTRAINT` | single-file-safe |
| 7 | `ADD CHECK` constraint | add `NOT VALID`, then `VALIDATE` | single-file-safe |
| 8 | `ALTER COLUMN SET NOT NULL` | add `NOT VALID` check, `VALIDATE`, then `SET NOT NULL` | single-file-safe |
| 9 | `ADD PRIMARY KEY` | unique index `CONCURRENTLY`, then attach | single-file-safe |
| 10 | Lock queue behind a long open transaction | add `lock_timeout` (the retry part is expand-contract) | single-file-safe fix + expand-contract retry |

Classification summary:

- **Single-file-safe — cases 4–9** (and the `lock_timeout` fix in case 10): `planRewrite` emits a `<name>.safe.sql` reran on a fresh throwaway database, reporting before/after numbers.
- **Expand-contract — cases 1–3** and the retry half of case 10: the skill reports BLOCKS and prints the staged expand-and-contract playbook; no `.safe.sql` is fabricated.
- **FAILED — case 1 on a non-empty table**: `ADD COLUMN NOT NULL` with no default cannot run as written.
