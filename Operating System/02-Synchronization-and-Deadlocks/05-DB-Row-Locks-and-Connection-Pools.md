# DB Row Locks & Connection Pools

How do OS concepts like **Mutexes, Semaphores, Race Conditions, and Deadlocks** show up in real backend interviews? Mostly in **Database Row Locks** and **Connection Pools**!

---

## 1. 30-Second Interview Answers

- **DB Row Locks:** *"A row lock prevents two concurrent database transactions from corrupting the same database row at the same time. Shared (`S`) locks allow multiple readers, while Exclusive (`X`) locks (taken on `UPDATE`, `DELETE`, or `SELECT ... FOR UPDATE`) grant write access to only one transaction until it commits or rolls back."*
- **Connection Pools:** *"A connection pool maintains a reusable cache of open database connections—behaving like a bounded Semaphore—so app threads don't pay expensive TCP/TLS/auth setup costs on every query and don't overwhelm the database server with thousands of idle or active connections."*

---

## 2. Database Row Locks (OS Mutexes Applied to Data)

### Types of Row Locks

| Lock Mode | SQL Trigger | Who Can Hold It Together? | Purpose |
| :--- | :--- | :--- | :--- |
| **Shared Lock (`S`)** | `SELECT ... FOR SHARE` | Multiple transactions can hold `S` locks on the same row | Ensures the row isn't modified while you read it |
| **Exclusive Lock (`X`)** | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` | **Only ONE** transaction at a time (blocks other `X` and `S` locks) | Prevents lost updates and dirty writes |

> **MVCC Bonus Point (PostgreSQL / MySQL InnoDB):** A normal `SELECT` usually does **NOT** acquire row locks in MVCC databases—it reads a consistent historical snapshot without blocking writers, and writers don't block readers! Locks happen on writes (`UPDATE`/`DELETE`) or explicit locking reads (`FOR UPDATE` / `FOR SHARE`).

### Lock Compatibility Matrix
```text
              Requested Lock
             |   S   |   X   |
Held   ------+-------+-------+
Lock     S   |  YES  |  NO   |  (Readers share with readers; writers must wait)
         X   |  NO   |  NO   |  (Exclusive means nobody else gets S or X)
```

---

## 3. Pessimistic Locking vs Optimistic Locking

When solving a race condition like *"Two users buying the last concert ticket at the same time"*, interviewers ask which locking strategy you'd pick:

### A. Pessimistic Locking (`SELECT ... FOR UPDATE`)
*"Assume a conflict WILL happen, so lock the row first."*
```sql
BEGIN;
SELECT stock FROM products WHERE id = 42 FOR UPDATE;  -- Acquires Exclusive (X) Row Lock!
-- App checks: if stock > 0
UPDATE products SET stock = stock - 1 WHERE id = 42;
COMMIT;  -- Releases row lock
```
- **Pros:** Guarantees no wasted work/retries under high contention.
- **Cons:** Other transactions block waiting for the lock; longer transactions risk **deadlocks** and **connection pool exhaustion**.
- **Best for:** Financial transfers, flash-sale inventory, seat booking (high contention).

### B. Optimistic Locking (Version Column / CAS in SQL)
*"Assume a conflict is RARE—don't lock while thinking; verify at commit time."*
```sql
-- Step 1: Read row along with its version
SELECT stock, version FROM products WHERE id = 42;  -- Suppose version = 7

-- Step 2: Update ONLY if version hasn't changed (atomic Compare-And-Swap!)
UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = 42 AND version = 7 AND stock > 0;
```
- If `0 rows affected` → someone else updated it first! App safely retries or asks the user to refresh.
- **Pros:** Zero DB locks held during business logic/user think-time; no DB deadlocks!
- **Cons:** Under heavy contention, many requests fail and have to retry.
- **Best for:** Profile edits, document updates, low-to-medium contention systems.

---

## 4. How DB Deadlocks Happen (and How to Fix Them)

Just like OS threads, two SQL transactions can deadlock via **Hold and Wait + Circular Wait**:

```text
Transaction 1                               Transaction 2
---------------------------------------     ---------------------------------------
BEGIN;                                      BEGIN;
UPDATE accounts SET bal=bal-100 WHERE id=1; UPDATE accounts SET bal=bal-50 WHERE id=2;
  (Holds X-lock on Row 1)                     (Holds X-lock on Row 2)

UPDATE accounts SET bal=bal+100 WHERE id=2; UPDATE accounts SET bal=bal+50 WHERE id=1;
  (Waits for Row 2!)                          (Waits for Row 1!)  --> DEADLOCK!
```

### How the DB Handles It
The database builds a **Wait-For Graph**, detects the cycle within milliseconds, and **aborts/rolls back one victim transaction** (`Deadlock found when trying to get lock` / `ERROR: deadlock detected`).

### How Backend Engineers Prevent It
1. **Consistent Lock Ordering:** Always sort row IDs before updating or running `SELECT ... FOR UPDATE` (e.g., always lock `id = 1` before `id = 2`, or use `WHERE id IN (1, 2) ORDER BY id FOR UPDATE`).
2. **Keep Transactions Short:** Never make external HTTP calls (like Stripe/email APIs) while holding a DB transaction/row lock!
3. **Add Retry Logic:** Always wrap DB transactions in retry logic for transient serialization/deadlock errors.

---

## 5. Database Connection Pools

### Why Do We Need a Connection Pool?
Opening a brand-new database connection for every HTTP request is terribly slow and dangerous:
1. **High Latency:** TCP 3-way handshake + TLS handshake + DB authentication + DB server process/thread creation takes ~10–50 ms *before* your 1 ms SQL query even runs!
2. **DB Resource Exhaustion:** Every open connection eats ~5–10 MB of DB RAM (especially in process-per-connection DBs like PostgreSQL). 5,000 raw connections can crash the database!

### How a Connection Pool Works (OS Analogy: Counting Semaphore + Bounded Buffer)
```text
App Threads (500 concurrent requests)
   |   |   |   |   |
   v   v   v   v   v
+----------------------------------------+
|  Connection Pool (max_size = 20)       |  <-- Acts like Semaphore(20) + Queue
|  [Conn1] [Conn2] ... [Conn20]          |
+----------------------------------------+
           |               |
           v               v
     +--------------------------+
     |     Database Server      |
     +--------------------------+
```
- The pool pre-opens `min_idle` connections and caps total connections at `max_pool_size`.
- A thread calls `borrow()` (waits if all 20 are busy, fails with timeout if wait > `acquire_timeout`), runs its query, and returns the connection (`release()`).

### 3 Common Connection Pool Traps in Interviews

1. **"Why not set `max_pool_size = 500` so nobody ever waits?"**
   - More connections than DB CPU cores increases **DB context switching**, lock contention, and disk thrashing—making total throughput **drop**!
   - Industry rule of thumb (from HikariCP / PostgreSQL docs): A single DB server performs best with a relatively small pool—often around `(2 × DB_CPU_cores) + disk_spindles` (e.g., 10–30 active connections per DB server, split across app replicas, or fronted by **PgBouncer**!).
2. **Connection Pool Deadlock (Hold-and-Wait Bug!):**
   - Suppose `max_pool_size = 5`. 5 concurrent requests arrive; each borrows `conn_A`, and without releasing `conn_A`, calls a helper function `log_audit()` that tries to borrow a **second** connection `conn_B` from the same pool!
   - All 5 connections are held, and all 5 threads block forever waiting for a 6th connection → **Total app freeze!**
   - *Fix:* Never hold two pool connections in one call stack; pass the active connection/transaction down, and always set an `acquire_timeout`.
3. **Connection Leak:**
   - If an exception happens before `conn.close()` returns the connection to the pool, the pool silently loses slots until `max_pool_size` hits 0 free connections!
   - *Fix:* Always use context managers (`with pool.connection() as conn:`) or `try / finally`.

---

## 6. Most Asked Interview Questions & Answers

### Q1. What is the difference between `SELECT ... FOR UPDATE` and `SELECT ... FOR SHARE`?
**Interview Answer:**
`SELECT ... FOR UPDATE` acquires an **Exclusive (`X`) lock** on the selected rows—blocking other transactions from modifying *or* locking those rows until the transaction commits (used when you plan to update them). `SELECT ... FOR SHARE` acquires a **Shared (`S`) lock**—allowing other readers to also take `S` locks, while blocking anyone from modifying (`X`-locking) those rows until you finish.

### Q2. When do you choose Optimistic Locking vs Pessimistic Locking?
**Interview Answer:**
Use **Pessimistic Locking** (`SELECT ... FOR UPDATE`) when write contention on the same row is **high** (like flash-sale inventory or bank balances) and retries would fail repeatedly. Use **Optimistic Locking** (version column / conditional `UPDATE`) when contention is **low** or reads dominate, because it avoids holding DB locks and eliminates DB deadlocks.

### Q3. How can two database transactions deadlock, and how should your backend code handle it?
**Interview Answer:**
A deadlock occurs when Transaction 1 locks Row A and wants Row B, while Transaction 2 locks Row B and wants Row A. The database automatically detects the cycle and aborts one transaction as a victim. To prevent it, always **lock rows in a consistent sorted order** (e.g., by primary key `ASC`) and keep transactions tiny (never hold locks across external API calls). Also wrap transactions in safe retry logic in case a rare deadlock still occurs.

### Q4. Why is a Connection Pool better than opening a connection per request?
**Interview Answer:**
Opening a DB connection per request pays repeated TCP/TLS/auth handshake latency and burns DB server memory/process overhead—easily crashing the DB under traffic spikes. A connection pool reuses pre-opened connections and acts as a concurrency gate (`max_pool_size`) to protect the database from overload.

### Q5. Why can increasing DB `max_pool_size` from 20 to 500 actually hurt performance?
**Interview Answer:**
Because the database only has a fixed number of CPU cores (say 8 or 16). Giving it 500 active concurrent queries forces the DB OS and engine into heavy **context-switch thrashing**, CPU cache misses, and internal lock contention. Keeping a smaller pool lets queries queue cleanly in app memory and finish faster on the DB.

### Q6. What is a Connection Pool Deadlock and how does it happen?
**Interview Answer:**
It happens when every connection in a bounded pool is currently held by threads that each try to borrow a **second** connection from the same pool before releasing their first one (classic *Hold and Wait*). All threads wait forever for a connection to return unless an `acquire_timeout` breaks the wait. Always reuse the existing connection/transaction within a single request flow.
