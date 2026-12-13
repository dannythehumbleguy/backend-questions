[Русский](database.md) | English

[Backend](questions.en.md)

# Databases

## Fundamentals

**Transaction** — a set of operations that forms a logical unit of work with data.

**Data consistency** — the absence of internal contradictions in data according to the system's rules.

## Data models and keys

>## How do NoSQL and SQL databases differ?
> Frequency: sometimes

**Relational databases (SQL)** store data in clearly defined tables linked through keys.  
**NoSQL databases** cover a variety of data models, including document databases (*MongoDB*), graph databases (*Dgraph*), key-value stores (*Redis*), append-only storage models (Cassandra), and others.

Comparison:

| **SQL** | **NoSQL** |
| --- | --- |
| A defined storage format makes complex data relationships easier to express | Flexible formats make unstructured data easier to store |
| A powerful query language supports complex queries | Simpler query interfaces can process unstructured data efficiently |
| Stricter enforcement of ACID properties | Often designed for easy scaling and expansion |

>## Types of keys in relational databases
> Frequency: rarely

**Foreign key** – a column that establishes a relationship between two tables.  
**Primary key** – a column or group of columns that uniquely identifies a row in a table and can be referenced by a **foreign key**. A table has one primary key, which cannot contain `NULL`.

>## What types of primary keys are there? What are their advantages and disadvantages?
> Frequency: rarely

**Characteristics of UUID v4:**
- **Inserts**. When the primary key has a clustered index, inserting records at random locations can significantly slow down writes.
- **Reads**. UUID values are generated randomly, so their order in memory is also random, which can slow down reads.
- **Distributed generation**. Values can be generated independently without coordinating a sequence, for example on the client or in different databases, and then used together.
- **Anonymity**. A user who knows a UUID cannot infer the size of the table.
- **Size**. Uses 16 bytes, providing enough identifier space even for very large datasets.

**Characteristics of auto-incrementing keys (int, long):**
- **Inserts**. Even with a clustered primary-key index, inserts are fast because the database can append records to the end.
- **Reads**. Keys are generated in chronological order, so their order in memory can improve sequential reads.
- **Chronology**. The key contains information about the order in which records were created.
- **Size**. Uses 4 or 8 bytes. Once the corresponding numeric range is exhausted, you must take action.


>## Is there an identifier type that addresses the problems of UUID v4 and int/long keys?
> Frequency: rarely

**UUID v6 or ULID** preserve the main advantages of both approaches. Their first part contains a creation timestamp,
so identifiers are sorted chronologically in the database. The remaining part provides independent generation, as with UUID v4.  
<img src="images/uuidv6.png" width="600">

>## What are normal forms?
> Frequency: sometimes

Normal forms define levels of redundancy and inconsistent dependencies in database tables.

[Explanation of the first three normal forms, with examples.](details/normal-forms.en.md)

**Why normalize a database?**

- To create a clearer, more readable structure with explicit relationships.

**Why denormalize a database?**

- Fewer relationships can reduce the number of subqueries and joins, simplifying queries and improving performance.

## SQL and data loading

>## What is UNION?
> Frequency: rarely

**UNION** is an SQL keyword that combines the results of two queries. The corresponding columns selected from both tables must have compatible types.

>## How does HAVING differ from WHERE?
> Frequency: often

**WHERE** filters individual rows, while **HAVING** filters grouped results. Aggregate functions such as SUM, COUNT, and MAX can be used in **HAVING** conditions.

>## How can you insert 10,000 rows quickly?
> Frequency: rarely

In PostgreSQL, **COPY** loads data directly from a file into a table. It is faster than ordinary **INSERT** operations, which have more overhead related to WAL, indexes, triggers, nonbinary data transfer, and other work.

This is how bulk inserts work in [popular libraries](https://github.com/borisdj/EFCore.BulkExtensions/blob/master/EFCore.BulkExtensions.PostgreSql/SqlAdapters/PostgreSql/PostgreSqlAdapter.cs).

## Transactions and locking

>## What is ACID?
> Frequency: sometimes

**ACID** is a set of properties that ensure predictable transaction behavior.

There are four properties:
- **Atomicity** – all operations in a transaction complete together, or none of them do.
- **Consistency** – after a transaction completes, the data must remain in a consistent state.
- **Isolation** – concurrent transactions should not interfere with one another or see intermediate results.
- **Durability** – once a transaction has been reported as successful, its changes remain available even if a failure occurs immediately afterward.

>## What are transaction isolation levels? What concurrency anomalies can occur in a database?
> Frequency: often

[Transaction isolation levels and anomalies in PostgreSQL](details/transaction-isolation.en.md).

>## How do MVCC and VACUUM work in PostgreSQL?

[Row visibility, the cleanup horizon and a long-running query](details/mvcc.en.md).

>## How do optimistic and pessimistic locking differ?
> Frequency: sometimes

**Optimistic locking** checks at save time whether the row has changed since it was read. The application keeps no transaction open while the manager edits the price.

The application increments the product’s `version` column on every update. Each manager submits the version they read when opening the form.

```sql
-- Both managers read price = 1000 and version = 1
SELECT price, version FROM products WHERE id = 7;

-- Manager A
UPDATE products
SET price = 1200, version = version + 1
WHERE id = 7 AND version = 1; -- 1 row updated

-- Manager B, after A commits
UPDATE products
SET price = 900, version = version + 1
WHERE id = 7 AND version = 1; -- 0 rows updated
```

<img src="images/locking-optimistic.en.png" alt="A saves 1200 and advances the version to 2. B submits version 1, so the price stays at 1200." width="780">

Zero rows updated means someone changed or deleted the product. Here the application shows B the current price and asks them to review the change.

**Pessimistic locking** locks the row before changing it. In PostgreSQL, `SELECT … FOR UPDATE` makes other transactions wait before they can update, delete or lock the same row for update. A plain `SELECT` reads the visible version without waiting.

```sql
-- Transaction A
BEGIN;
SELECT price FROM products WHERE id = 7 FOR UPDATE;
UPDATE products SET price = 1200 WHERE id = 7;
COMMIT;
```

<img src="images/locking-pessimistic.en.png" alt="At Read Committed, B immediately reads 1000. SELECT FOR UPDATE waits for A to commit and returns 1200." width="780">

After the wait, the application compares the price with the original value. The price has changed, so B rolls back. `FOR UPDATE` does not perform that comparison.

## Indexes and search

>## What are indexes? What are their disadvantages?
> Frequency: often

An **index** is a data structure a database uses to access data more efficiently.

**Disadvantages of indexes:**

- Additional overhead when writing data.
- Storage space required for the index.
- Index usage must be monitored to ensure it actually provides a benefit.

>## What index types are commonly used in PostgreSQL?
> Frequency: sometimes

- **B-tree** (Balanced Tree) – the standard index for =, &gt;, &lt;, BETWEEN, and ORDER BY.
- **GiST** (Generalized Search Tree) – geospatial data (PostGIS), full-text search, and ranges.
- **GIN** (Generalized Inverted Index) – composite values such as arrays, JSONB, and full-text search.
- **Partial indexes** – index only a subset of the data.
- **Multicolumn indexes** – index several columns; column order matters.

>## How does GIN work?
> Frequency: rarely

**GIN (Generalized Inverted Index)** is an **inverted index** in PostgreSQL.

It stores a **key → list of documents mapping**.<br>
Like a search engine mapping a word to the pages where it appears.

**Example with** `pg_trgm` **(which splits words into trigrams)**

Example: the string `"telegram"`

**1. Split into trigrams: ␣te, tel, ele, leg, egr, gra, ram, am␣**

How GIN stores them:

```text
"tel" → {id=42}
"ele" → {id=42}
"leg" → {id=42}
"egr" → {id=42}
"gra" → {id=42}
"ram" → {id=42}
```

If the table contains more rows, each key has a list of `row_id` values.

**2. Query** `%gram%`

When we write:

```sql
SELECT * FROM docs WHERE content ILIKE '%gram%';
```

The substring `"gram"` is split into its trigrams: "gra" and "ram".

**3. GIN intersects the lists of rows containing** `"gra"` **and** `"ram"`**.**

```javascript
"gra" → { id=10, id=42, id=99 }
"ram" → { id=42, id=77 }
Intersection = { id=42 }
```

**4. GIN returns candidate rows. PostgreSQL then performs a recheck:**

- Retrieves the row `id=42 = "telegram"`.
- Checks it using the original `ILIKE '%gram%'` condition.
- Confirms the match.

This step is necessary because trigram search produces candidates rather than guaranteed exact matches. It can return false positives because the index does not preserve the order of the trigrams.

>## How can you implement fast string search?
> Frequency: rarely

### 1. **GIN/GiST index with the** `pg_trgm` **extension**

This is the most common approach for substring search.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_users_name_trgm ON users USING gin (LOWER(name) gin_trgm_ops);

SELECT * FROM users WHERE LOWER(name) LIKE '%lex%';
SELECT * FROM users WHERE name ILIKE '%lex%';
```

will use the trigram index.

---

### 2. **Full-Text Search (for word searches)**

If you need to search for **words** rather than substrings, use the built-in full-text search:

```sql
CREATE INDEX idx_users_name_fts ON users USING gin (to_tsvector('simple', LOWER(name)));

SELECT * FROM users
WHERE to_tsvector('simple', LOWER(name)) @@ to_tsquery('alex');
```

This approach searches for **words**, rather than arbitrary substrings.

>## How do clustered and nonclustered indexes differ?
> Frequency: often

A **clustered index** stores the actual data rows sorted by a specified key, so a table can have only one. Without a clustered index, data rows are stored in a heap. PostgreSQL does not have this type of index.

A **nonclustered index** is a separate structure that provides ordered access to data rows. It references rows in the heap or uses their clustered-index keys. A table can have multiple nonclustered indexes.

**Detail 1**: Updating the clustering key also requires updating nonclustered indexes that store that key.<br>
**Detail 2**: Clustered indexes benefit from data locality, making sequential reads of several rows faster.

>## What is index selectivity?
> Frequency: sometimes

**Selectivity** describes how many distinct groups a column's values divide the rows into. More distinct groups mean higher selectivity, a greater likelihood of the database using an available index, and typically more efficient index access.

## Performance

>## What is a query execution plan / EXPLAIN?
> Frequency: often

[Reading EXPLAIN and EXPLAIN ANALYZE in PostgreSQL — metrics, operations and five examples](details/explain/Explain.en.md).

>## How can you improve database performance?
> Frequency: sometimes

**Diagnostics**

- Inspect query execution plans, for example with **EXPLAIN** in PostgreSQL.
- Inspect the SQL generated by the ORM.

**One instance:**

- **Add indexes**. Index columns frequently used in queries to speed up access.
- **Remove indexes**. For write-heavy tables, removing unnecessary indexes can make writes faster.
- **Queries**. Optimize their implementation.
- **Transaction isolation levels**. Consider lowering the isolation level.
- **Locking**. Reevaluate the choice between pessimistic and optimistic locking.
- **Data compression**. Compression can reduce transferred data volume.
- **CQRS**. Separate reads and writes.
- **Hardware**. Use a more powerful database machine.
- **Cache**. A cache in front of the database reduces the number of queries.
- **Another database**. Choose a database suited to the data and workload (**OLAP/OLTP**).
- [**Partitioning**](details/partitioning-and-sharding.en.md). Store a table in separate partitions within one instance.

**Multiple instances:**

- **Replication**. Copies of the same data on different instances can improve read throughput.
- [**Sharding**](details/partitioning-and-sharding.en.md). Distribute a dataset across instances to improve write throughput.
