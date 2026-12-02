# Most Asked Interview Questions: Synchronization, Deadlocks & DB Locks

Use this sheet for **quick 10-minute revision** before OS or Backend Engineering interviews. For full explanations and code examples, see the individual files in this folder:
- [Race Condition & Critical Section](./01-Race-Condition-and-Critical-Section.md)
- [Mutex vs Semaphore](./02-Mutex-vs-Semaphore.md)
- [Producer-Consumer Problem](./03-Producer-Consumer-Problem.md)
- [Deadlocks & 4 Coffman Conditions](./04-Deadlocks-and-4-Conditions.md)
- [DB Row Locks & Connection Pools](./05-DB-Row-Locks-and-Connection-Pools.md)

---

## Part 1: Rapid-Fire One-Liners

1. **What causes a Race Condition?**
   Two or more threads concurrently reading and modifying shared mutable state without synchronization, making output depend on OS scheduling order.
2. **3 Critical Section requirements?**
   Mutual Exclusion, Progress, and Bounded Waiting.
3. **Mutex vs Binary Semaphore?**
   A Mutex has **strict ownership** (only the locking thread can unlock it); a Semaphore is an ownership-free counter used for resource pooling or thread signaling.
4. **Spinlock vs Mutex?**
   A Spinlock busy-waits in a CPU loop (good only for nanosecond kernel locks on multi-core); a Mutex puts waiting threads to sleep (good for normal app/I/O locks).
5. **Producer-Consumer lock ordering rule?**
   Always call `wait(empty)` / `wait(full)` **before** `lock(mutex)`—otherwise a thread sleeps while holding `mutex` and causes a deadlock.
6. **4 Coffman conditions for Deadlock?**
   Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait.
7. **Most practical way to prevent deadlocks?**
   Break Circular Wait using **Global Lock Ordering** (always acquire multiple locks in ascending ID order).
8. **Deadlock vs Livelock vs Starvation?**
   Deadlock = frozen blocked; Livelock = actively running & retrying in sync with zero progress; Starvation = others progress while one victim never gets scheduled/locked.
9. **Optimistic vs Pessimistic DB locking?**
   Pessimistic locks upfront (`SELECT ... FOR UPDATE`) for high contention; Optimistic checks a `version` column at `UPDATE` time for low contention.
10. **Why cap Connection Pool size?**
    Too many active DB connections cause DB CPU context-switch thrashing and RAM exhaustion; a small bounded pool + queue maximizes throughput.

---

## Part 2: Tricky Conceptual Questions

### 1. What is the **ABA Problem** in lock-free `Compare-And-Swap (CAS)`?
**Interview Answer:**
Suppose Thread 1 reads value `A` at a memory address (or top of a lock-free stack), then gets paused before calling `CAS(addr, A, C)`. Meanwhile, Thread 2 changes `A → B → A` (e.g., pops node `A`, frees/reuses it, pushes `A` back). Thread 1 wakes up, sees the value is still `A`, so `CAS` succeeds—even though the underlying structure changed in between!
- **Fix:** Pair the value/pointer with a **version counter / tag** (e.g., `(A, v1)` → `(B, v2)` → `(A, v3)`), so `CAS` notices `v1 != v3`.

### 2. What is **Priority Inversion**, and why can a Mutex solve it while a Semaphore cannot?
**Interview Answer:**
Priority Inversion happens when a High-priority thread blocks waiting on a lock held by a Low-priority thread, while a Medium-priority thread keeps preempting the Low-priority thread—stalling the High-priority thread behind a Medium one.
- **Why Mutex helps:** A Mutex tracks **who owns it**, so the OS can use **Priority Inheritance** (temporarily boosting the Low-priority owner to High priority so it finishes and releases the lock). A Semaphore has no concept of an owner thread, so the OS doesn't know whom to boost!

### 3. Why must you use `while` instead of `if` around `cond.wait()`?
**Interview Answer:**
Because of **spurious wakeups** (the OS can wake a sleeping thread unexpectedly) and **stolen wakeups** (another consumer thread may steal the item between `notify()` and this thread reacquiring the mutex). A `while` loop guarantees the condition is truly met before proceeding.

### 4. If a system prevents all deadlocks, is it automatically free of Starvation?
**Interview Answer:**
No! For example, breaking *No Preemption* by releasing locks and retrying can still starve an unlucky thread, and an unfair lock/scheduler can keep letting new high-priority threads jump ahead of a waiting thread indefinitely (causing **Starvation** even with zero deadlocks).

### 5. Why shouldn't you use a single `lock` across your entire application (Coarse-Grained Locking)?
**Interview Answer:**
A single global lock eliminates race conditions and deadlocks easily, **but destroys concurrency**—turning a multi-core application into a single-threaded bottleneck! Instead, use **fine-grained locking** (e.g., lock per user/bucket/shard) paired with consistent lock ordering to avoid deadlocks.

---

## Part 3: Real-World Backend & DB Interview Scenarios

### Scenario 1: *"Two concurrent wallet transfer requests hit your API: User 1 sends \$50 to User 2, and User 2 simultaneously sends \$30 to User 1. How do you prevent BOTH lost updates AND deadlocks?"*
**Interview Answer:**
1. **Prevent Lost Updates:** Wrap each transfer in a DB transaction using **row-level exclusive locks** (`SELECT ... FOR UPDATE`) or an atomic conditional update (`UPDATE ... SET balance = balance - 50 WHERE id = 1 AND balance >= 50`).
2. **Prevent Deadlocks:** Break **Circular Wait** by enforcing **Global Lock Ordering**—always lock the lower account ID first (`min(from_id, to_id)` before `max(from_id, to_id)`), and add retry logic in case a DB deadlock error still occurs.

### Scenario 2: *"10,000 users hit 'Book Last Seat' at the exact same millisecond. Should you use an in-memory Python `threading.Lock()`, DB Optimistic Locking, or DB Pessimistic Locking?"*
**Interview Answer:**
- **Never** rely only on an in-memory `threading.Lock()` if you run multiple worker processes or multiple backend servers—each process has its own lock, so 2 servers will still double-book!
- For **1 last seat under extreme spike contention**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)** or an atomic conditional SQL update (`UPDATE seats SET status='BOOKED' WHERE id=X AND status='AVAILABLE'`) ensures instant clean conflict resolution without 9,999 retries. (Or use a distributed lock / Redis atomic `SETNX` / Lua script in front of the DB to protect the DB from getting hammered!)

### Scenario 3: *"Your service has `db_pool_size = 10` and `worker_threads = 20`. Under heavy traffic, all 20 threads freeze forever even though the DB server CPU is at 5%. What could be wrong?"*
**Interview Answer:**
Likely a **Connection Pool Deadlock** or **Connection Leak**:
- **Pool Deadlock:** 10 threads each borrowed 1 connection (`conn1`), kept it open, and inside a nested helper tried to borrow a 2nd connection (`conn2`) from the same pool of size 10—causing Hold-and-Wait exhaustion!
- **Connection Leak:** Earlier exceptions skipped `conn.close()`, leaking connections until 0 remained in the pool.
- **Fix:** Always configure `acquire_timeout` (fail fast instead of hanging forever), pass the existing connection/transaction into nested helpers, and always wrap borrow/release in `with` / `try...finally`.

### Scenario 4: *"Inside a DB transaction holding `SELECT ... FOR UPDATE` on a user's wallet row, your code calls an external Payment Gateway HTTP API (which takes 2–5 seconds). Why is this a terrible bug?"*
**Interview Answer:**
Holding a database row lock AND a DB connection from the connection pool across a slow 2–5 second network call:
1. Blocks every other request touching that user's row for seconds.
2. Ties up scarce connection pool slots—under even modest traffic (e.g., 20 concurrent payments with a pool size of 20), **your entire application goes down** waiting for DB connections!
- **Fix:** Never perform external network I/O inside an open DB transaction. Call the payment API outside the transaction (using idempotency keys / saga / outbox pattern) and keep DB transactions strictly to fast local queries.
