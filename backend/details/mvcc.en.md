[Русский](mvcc.md) | English

# How do MVCC and VACUUM work in PostgreSQL?

With **MVCC (Multiversion Concurrency Control)**, PostgreSQL stores multiple physical versions of the same logical row. An `UPDATE` creates a new version and marks the previous one as replaced.

![The physical row versions and their xmin and xmax fields before and after the update](../images/mvcc-row-versions.en.png)

`xmin` identifies the transaction that created a version. In this example, `xmax` identifies the transaction that replaced it.

- **Before transaction 20 commits**, another reader sees 100. The update that replaces 100 with 200 is still uncommitted.
- **After the commit**, a snapshot that includes the update shows 200. An earlier snapshot that excludes the update still shows 100.
- **If transaction 20 rolls back**, the original version with value 100 remains visible.

## What is VACUUM and when does autovacuum run?

`VACUUM` removes dead row versions and makes their space available for reuse. Autovacuum runs this maintenance automatically.

### PostgreSQL 18 defaults

| Setting | Default | Purpose |
|---|---:|---|
| `autovacuum` | `on` | Enables automatic maintenance. |
| `autovacuum_naptime` | `1min` | Minimum interval between runs for the same database. |
| `autovacuum_vacuum_threshold` | `50` | Base threshold for updates and deletes. |
| `autovacuum_vacuum_scale_factor` | `0.2` | Adds 20% of the estimated table row count to the base threshold. |
| `autovacuum_vacuum_max_threshold` | `100000000` | Caps the threshold for updates and deletes. |
| `autovacuum_vacuum_insert_threshold` | `1000` | Base threshold for inserts. |
| `autovacuum_vacuum_insert_scale_factor` | `0.2` | Adds 20% of the estimated row count, scaled by the fraction of pages that are not fully frozen. |

For a table with an estimated one million rows, the update and delete threshold is 200,050. The table becomes eligible for vacuuming when the estimated number of dead row versions exceeds that threshold.

## When can VACUUM remove an old version, and what delays cleanup?

In this example, 10 and 20 are the transaction IDs of the two writers.

1. Transaction 10 inserts the row and commits V1. Its `xmin` is 10.
2. Another session starts a long-running `SELECT` at Read Committed. Its snapshot sees V1. **Reading a row creates no physical copy.** The snapshot has its own `xmin` boundary, which PostgreSQL does not write into the row header.
3. Transaction 20 updates the row. Its ID becomes the `xmax` of V1 because it replaced V1, and the `xmin` of V2 because it created V2.

![Transaction 10 creates V1. Transaction 20 replaces V1 and creates V2.](../images/vacuum-horizon.en.png)

**When can V1 be removed?** Transaction 20 must commit, and the cleanup horizon must advance past 20 (`xmax = 20`). Assume no other transactions or snapshots hold back the horizon.

![The reader’s snapshot keeps the cleanup horizon at or below 20 until the SELECT finishes.](../images/vacuum-timeline.en.png)

- **Before commit**, transaction 20 can still roll back, leaving V1 as the current version.
- **After commit**, new Read Committed queries see V2. The long-running `SELECT` still sees V1, so its snapshot holds back the cleanup horizon.
- **When the Read Committed query finishes**, it releases its snapshot even if the transaction stays open. The horizon advances past 20. The next `VACUUM` can remove V1. A second `SELECT` in the same transaction gets a new snapshot and sees V2.

At **Repeatable Read and Serializable**, the reader keeps its snapshot until `COMMIT` or `ROLLBACK`. A second query still sees V1, so `VACUUM` must preserve it even after the first query finishes.
