[Русский](transaction-isolation.md) | English

# Transaction isolation levels

An **isolation level** determines which changes a transaction can see from other transactions and which outcomes are possible when transactions run concurrently.

## Transaction anomalies

Time runs from top to bottom. Red highlights the step where the anomaly becomes visible.

### Dirty read

A transaction reads another transaction’s uncommitted change. If the writer rolls back, the value the reader saw is never committed.

<img src="../images/anomaly-dirty-read.en.png" alt="A reads a balance of 200 before B rolls back the change." width="760">

PostgreSQL prevents dirty reads. At step 3, a plain `SELECT` returns 100.

### Dirty write

A transaction overwrites another transaction’s uncommitted change to the same row.

<img src="../images/anomaly-dirty-write.en.png" alt="B overwrites 200 with 300 before A commits." width="760">

In PostgreSQL, the second `UPDATE` at step 3 waits for A to finish.

### Lost update

A client calculates a new value from stale data and overwrites a change another client has already committed.

<img src="../images/anomaly-lost-update.en.png" alt="Both clients read 30. A writes 40, then B writes 35. The expected balance was 45." width="760">

The first client’s increment is lost. To preserve both increments, calculate the new balance in the `UPDATE` itself. The second update then applies its increment to the updated balance or fails with a serialization error if the isolation level requires a retry.

```sql
UPDATE accounts SET balance = balance + 10 WHERE id = 1; -- 30 → 40
UPDATE accounts SET balance = balance + 5  WHERE id = 1; -- 40 → 45
```

### Non-repeatable read

A transaction reads **the same row** again and finds a different value or no row at all. Another transaction committed an update or deletion between the two reads.

<img src="../images/anomaly-non-repeatable-read.en.png" alt="A reads 100 before B commits and 200 afterward for the same account." width="760">

### Phantom read

A transaction repeats a query **with the same condition** and gets a different set of rows after another transaction commits. The number of rows can stay the same.

<img src="../images/anomaly-phantom-read.en.png" alt="The first query returns open orders 1, 2 and 3. After B commits, the same query also returns order 4." width="760">

### Read skew

A transaction reads related values from different snapshots. The values it sees never existed together in any committed state of the database.

<img src="../images/anomaly-read-skew.en.png" alt="A reads account 1 before a transfer of 30 and account 2 afterward, getting a total of 230." width="760">

The accounts total 200 both before and after the transfer. Transaction A counts the transferred 30 twice.

### Write skew

Two transactions check the same condition and update different rows. Each change alone preserves the condition, but together they violate it.

At least one doctor must remain on duty. Each doctor can go off duty only if another doctor is still on duty.

<img src="../images/anomaly-write-skew.en.png" alt="Both doctors see two doctors on duty and each goes off duty. After both transactions commit, no one is on duty." width="760">

If the transactions ran one at a time, the second doctor would see that they were the only one left and stay on duty.

The same problem can occur when booking a meeting room. If no bookings overlap the requested time slot, `SELECT ... FOR UPDATE` finds no rows to lock. Both transactions can pass the availability check and insert overlapping bookings.

## Which anomalies does each PostgreSQL isolation level prevent?

**Yes** means the level prevents the anomaly. Both transactions use the same isolation level without explicit locks. Each client reads, calculates and writes within a single transaction.

PostgreSQL accepts Read Uncommitted and gives it the same guarantees as Read Committed, the default. PostgreSQL also prevents phantom reads at Repeatable Read, although the SQL standard allows them at that level.

If PostgreSQL returns a serialization failure (`40001`), retry the entire transaction, including all checks.

| Anomaly | Read Uncommitted | Read Committed | Repeatable Read | Serializable |
|---|---|---|---|---|
| Dirty read | Yes | Yes | Yes | Yes |
| Dirty write | Yes | Yes | Yes | Yes |
| Lost update | No | No | Yes | Yes |
| Non-repeatable read | No | No | Yes | Yes |
| Phantom read | No | No | Yes | Yes |
| Read skew | No | No | Yes | Yes |
| Write skew | No | No | No | Yes |
