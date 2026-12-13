[Русский](Explain.md) | English

[Databases](../../database.en.md#performance)

# How to read EXPLAIN in PostgreSQL

A **query plan** is a tree of operations PostgreSQL chooses to execute a SQL statement. Indentation shows the tree structure. Child nodes pass rows to their parents.

- `EXPLAIN` shows the plan and the planner’s estimates without executing the query.
- `EXPLAIN ANALYZE` runs the query and reports actual times, row counts and executions for each node.
- `EXPLAIN (ANALYZE, BUFFERS)` explicitly includes block access statistics. PostgreSQL 18 includes them by default with `ANALYZE`.

**`EXPLAIN ANALYZE` executes `INSERT`, `UPDATE` and `DELETE` statements.** These statements can change stored data.

The plans below are abridged and use illustrative numbers. Each example stands on its own.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM users WHERE id = 42;
```

```text
Index Scan using users_pkey on users
  (cost=0.29..8.31 rows=1 width=64)
  (actual time=0.015..0.017 rows=1 loops=1)
  Index Cond: (id = 42)
  Buffers: shared hit=3
Planning Time: 0.120 ms
Execution Time: 0.035 ms
```

## Key metrics

| Field | Meaning |
|---|---|
| `cost=0.29..8.31` | Estimated cost to produce the first row and to complete the node, in arbitrary cost units. These values cannot be compared directly with milliseconds |
| `rows` next to `cost` | Estimated rows returned per execution |
| `width=64` | Estimated average output row size in bytes |
| `actual time=0.015..0.017` | Time to the first row and to completion in milliseconds, averaged over executions |
| `rows` next to `actual time` | Actual rows returned per execution on average |
| `loops` | Number of times the node ran |
| `Index Cond` | Search condition applied by the index |
| `Filter` | Additional condition applied to candidate rows |
| `Rows Removed by Filter` | Average number of rows discarded per execution |
| `Buffers: shared hit` | Number of block accesses served from PostgreSQL’s shared buffer cache |
| `Buffers: shared read` | Blocks loaded into shared buffers. The operating system may have cached some of them |
| `Planning Time` | Time spent planning the query |
| `Execution Time` | Time spent executing the query, excluding planning and network transfer to the client |

Parent nodes include their children’s time and buffer usage. Adding all nodes together counts some work more than once.

## Common operations

| Operation | What it does |
|---|---|
| `Seq Scan` | Reads the table sequentially |
| `Index Scan` | Searches an index and fetches rows from the table |
| `Index Only Scan` | Gets values from the index. Some visibility checks may still require table access |
| `Bitmap Index Scan` | Marks candidate row locations in a bitmap |
| `Bitmap Heap Scan` | Reads table pages identified by the bitmap |
| `Nested Loop` | Runs the inner node for each outer row |
| `Hash Join` | Builds a hash table from one input and probes it with the other |
| `Merge Join` | Matches two inputs sorted by the join key |
| `Sort` | Sorts rows |
| `Aggregate` | Computes aggregates such as `COUNT` or `SUM` |

## 1. Reading a whole table to return one row

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'user@mail.com';
```

```text
Seq Scan on users
  (cost=0.00..22000.00 rows=1 width=64)
  (actual time=12.30..85.20 rows=1 loops=1)
  Filter: (email = 'user@mail.com')
  Rows Removed by Filter: 999999
```

**`rows=1` counts the rows returned.** The filter discarded 999,999 more. PostgreSQL examined one million rows in total.

```sql
CREATE INDEX idx_users_email ON users (email);
```

With an index on `email`, the plan might look like this.

```text
Index Scan using idx_users_email on users
  (actual time=0.03..0.04 rows=1 loops=1)
  Index Cond: (email = 'user@mail.com')
```

PostgreSQL now searches the index for the email address. When a query needs most of the table, a `Seq Scan` can be faster.

## 2. Too many table lookups despite an index

A **lookup** here means fetching a missing column from the table. PostgreSQL can do this inside an `Index Scan`. SQL Server can show a separate `Key Lookup` or `RID Lookup` operator.

```sql
CREATE INDEX idx_orders_status ON orders (status);

EXPLAIN ANALYZE
SELECT id FROM orders
WHERE status = 'paid' AND amount > 10000;
```

```text
Index Scan using idx_orders_status on orders
  (actual time=0.04..120.50 rows=10 loops=1)
  Index Cond: (status = 'paid')
  Filter: (amount > 10000)
  Rows Removed by Filter: 99990
```

The index found 100,000 paid orders. PostgreSQL fetched the rows to check the amounts. Only 10 orders matched. **A row lookup does not always require a physical disk read.** Several rows can share a page, and the page may already be cached.

### Multicolumn index

```sql
CREATE INDEX idx_orders_status_amount ON orders (status, amount);
```

```text
Index Scan using idx_orders_status_amount on orders
  (actual time=0.03..0.10 rows=10 loops=1)
  Index Cond: ((status = 'paid') AND (amount > 10000))
```

Both conditions now appear in `Index Cond`. Within paid orders, PostgreSQL can jump directly to amounts above 10,000. It still fetches `id` from the table.

### Covering index

```sql
CREATE INDEX idx_orders_covering ON orders (status, amount) INCLUDE (id);
```

```text
Index Only Scan using idx_orders_covering on orders
  (actual time=0.02..0.05 rows=10 loops=1)
  Index Cond: ((status = 'paid') AND (amount > 10000))
  Heap Fetches: 0
```

`INCLUDE` stores `id` in the index for output. Moving `amount` from the search key to `INCLUDE` would prevent a range scan on the amount.

`Heap Fetches: 0` means that visibility checks required no table access. If the visibility map does not mark a page as all-visible, PostgreSQL checks visibility in the table.

### Two separate indexes

When separate indexes on `status` and `amount` already exist, PostgreSQL can intersect their results.

```text
Bitmap Heap Scan on orders
  Recheck Cond: ((status = 'paid') AND (amount > 10000))
  -> BitmapAnd
       -> Bitmap Index Scan on idx_orders_status
            Index Cond: (status = 'paid')
       -> Bitmap Index Scan on idx_orders_amount
            Index Cond: (amount > 10000)
```

`BitmapAnd` intersects the bitmaps. `Bitmap Heap Scan` then reads the relevant table pages. This approach can avoid creating another index.

## 3. A fast lookup runs 100,000 times

```sql
EXPLAIN ANALYZE
SELECT o.id, u.name
FROM orders o
JOIN users u ON u.id = o.user_id;
```

```text
Nested Loop
  (actual time=0.05..950.00 rows=100000 loops=1)
  -> Seq Scan on orders o
       (actual time=0.01..25.00 rows=100000 loops=1)
  -> Index Scan using users_pkey on users u
       (actual time=0.007..0.008 rows=1 loops=100000)
       Index Cond: (id = o.user_id)
```

Each order triggers a user lookup. One lookup takes 0.008 ms on average. **The inner node takes about 800 ms in total** (0.008 × 100,000). The parent’s 950 ms already includes that time.

For large inputs, the planner may choose a `Hash Join`.

```text
Hash Join
  Hash Cond: (o.user_id = u.id)
  -> Seq Scan on orders o
  -> Hash
       -> Seq Scan on users u
```

PostgreSQL builds a hash table of users once and probes it for each order.

## 4. The planner expected 100 rows and got 500,000

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE status = 'pending';
```

```text
Index Scan using idx_orders_status on orders
  (cost=0.42..45.00 rows=100 width=128)
  (actual time=0.04..650.00 rows=500000 loops=1)
  Index Cond: (status = 'pending')
```

The planner underestimated the row count by a factor of 5,000. That can lead to an expensive scan or join strategy.

Large data changes can leave statistics out of date. A separate command refreshes them.

```sql
ANALYZE orders;
```

`ANALYZE orders` updates table statistics. `EXPLAIN ANALYZE` runs and measures the query. Persistent estimation errors can also stem from skewed data or correlations between filter conditions.

## 5. A sort spills to disk

```sql
EXPLAIN ANALYZE
SELECT * FROM orders ORDER BY created_at;
```

```text
Sort
  (actual time=850.00..1100.00 rows=1000000 loops=1)
  Sort Key: created_at
  Sort Method: external merge  Disk: 128000kB
  -> Seq Scan on orders
       (actual time=0.02..120.00 rows=1000000 loops=1)
```

`external merge` and `Disk` show that the sort used temporary files.

| Method | How it works |
|---|---|
| `quicksort` | Sorts rows in memory |
| `top-N heapsort` | Keeps only the best N rows, for example with `ORDER BY … LIMIT 10` |
| `external merge` | Sorts data in batches and merges them using temporary files |

Selecting fewer rows or columns reduces the amount of data to sort. An index on `created_at` can supply rows in the requested order without a separate sort. This is especially useful with a small `LIMIT`.

**`work_mem` sets a base memory budget per operation.** A single query may run several sorts. Each parallel worker can also use its own memory.

## What to look for in a plan

| Signal | Possible performance impact |
|---|---|
| `Seq Scan` discards almost every row | A selective condition may lack a suitable index |
| `Index Scan` discards many rows through a `Filter` | Some conditions are checked after fetching table rows |
| High `loops` | A fast inner node can take significant time across all executions |
| Estimated and actual `rows` differ greatly | The planner may have chosen an inefficient scan or join |
| Many `Heap Fetches` in an `Index Only Scan` | Frequent table access for visibility checks |
| `external merge` | Sorting uses temporary files |
| High `shared read` | Many blocks had to be loaded into PostgreSQL’s buffer cache |
