# Race Condition & Critical Section

## 1. 30-Second Interview Answers

- **Race Condition:** *"A race condition happens when two or more threads or processes access and modify shared data concurrently without proper synchronization, and the final result depends on the unpredictable order (timing) in which the OS schedules them."*
- **Critical Section:** *"A critical section is the specific block of code where a thread reads or writes shared resources (like a shared variable, file, or buffer). To avoid race conditions, only one thread should execute inside that critical section at a time."*

---

## 2. Understanding Race Conditions with a Classic Example

Suppose your bank account has `balance = 1000`. Two threads (e.g., two simultaneous ATM/UPI requests) both try to withdraw `300`.

Expected result: `1000 - 300 - 300 = 400`.

Why does `balance -= 300` fail without a lock? Because at the CPU level, it is **3 separate steps** (`READ`, `SUBTRACT`, `WRITE`), NOT 1 single atomic step!

```text
Initial balance = 1000

Time    Thread 1 (withdraw 300)             Thread 2 (withdraw 300)
----    ---------------------------         ---------------------------
 t1     READ balance  -> gets 1000
 t2     (OS context switch!)                READ balance  -> gets 1000
 t3                                         SUBTRACT 300  -> 700
 t4                                         WRITE balance = 700
 t5     SUBTRACT 300  -> 700
 t6     WRITE balance = 700  (OVERWRITES!)

Final balance = 700  <-- BUG! Rs 300 vanished (Lost Update)!
```

### Another Common Pattern: Check-Then-Act Race
```python
# Dangerous without a lock!
if stock_count > 0:         # Thread 1 & Thread 2 both see stock_count == 1
    stock_count -= 1        # Both decrement -> stock_count becomes -1!
```

---

## 3. The Critical Section Problem

Any correct solution to protect a critical section **must satisfy 3 conditions** (classic OS textbook + interview question):

1. **Mutual Exclusion:**
   If Thread A is executing inside its critical section, **no other thread** can enter the critical section for that shared resource at the same time.
2. **Progress:**
   If no thread is currently in the critical section and one or more threads want to enter, only threads outside their remainder section can participate in deciding who enters next, and **that decision cannot be postponed forever**. (No artificial deadlock when the resource is free.)
3. **Bounded Waiting (No Starvation):**
   Once a thread requests to enter its critical section, there must be a **limit** on how many times other threads can enter before this waiting thread gets its turn.

```text
do {
    acquire_lock();      // Entry Section  (wait until safe)
    // ----------------
    // CRITICAL SECTION  (only 1 thread allowed here at a time)
    // ----------------
    release_lock();      // Exit Section   (let next thread in)
    // Remainder Section (normal non-shared code)
} while (true);
```

---

## 4. How Critical Sections Are Protected in Practice

### A. Locks / Mutexes (Sleep-Waiting)
If the lock is already taken, the waiting thread is put to **sleep (Blocked state)** by the OS and woken up when the lock is released. Best for most applications and medium/long critical sections.

```python
import threading

balance = 1000
lock = threading.Lock()

def withdraw(amount: int) -> None:
    global balance
    with lock:  # Acquires lock on enter, always releases on exit (even on error)
        balance -= amount
```

### B. Spinlocks (Busy-Waiting)
If the lock is taken, the thread **stays on the CPU in a tight loop** checking *"Is it free yet? Is it free yet?"*.
- **When Spinlock is BETTER:** Inside OS kernels or ultra-short critical sections (a few nanoseconds) on a **multi-core CPU**, where sleeping + doing two OS context switches (microseconds) would be much slower than spinning briefly.
- **When Spinlock is TERRIBLE:** On a **single-core CPU** (spinning thread hogs the 1 core so the lock holder can't even run to release the lock!) or for long operations like I/O.

### C. Hardware Atomic Operations (Lock-Free)
Modern CPUs provide indivisible hardware instructions like **`Compare-And-Swap (CAS)`**, `Test-And-Set`, and `Fetch-And-Add`.
- Example: `atomic_increment(&counter)` executes as a single uninterruptible hardware step—no OS lock or context switch needed!
- Foundation of lock-free data structures, Java `AtomicInteger`, C++ `std::atomic`, and Go `sync/atomic`.

---

## 5. Spinlock vs Mutex Comparison

| Feature | Mutex (Sleeping Lock) | Spinlock (Busy-Wait Lock) |
| :--- | :--- | :--- |
| **When lock is busy** | Thread sleeps (`Blocked`), OS switches to another ready thread | Thread loops continuously on CPU checking the lock |
| **CPU usage while waiting** | Zero (sleeping) | 100% of one core while spinning |
| **Overhead when uncontended / tiny hold** | Higher (syscall/sleep/wake overhead) | Very low (no context switch!) |
| **Works well on 1-core CPU?** | Yes | No (causes severe waste or deadlock if non-preemptive) |
| **Typical Use Case** | Application code, I/O, DB, general shared state | OS kernel internals, tiny nanosecond locks on multi-core |

---

## 6. Most Asked Interview Questions & Answers

### Q1. What is a race condition? Give a real-world example.
**Interview Answer:**
A race condition occurs when multiple threads/processes read and write shared state concurrently, making the final output depend on execution timing. A classic example is two concurrent API requests reading the same account balance (`1000`), subtracting `300` locally, and both writing `700` back—causing a lost update (`700` instead of `400`). Another is two users buying the last remaining item in inventory simultaneously via an unguarded check-then-act (`if qty > 0: qty -= 1`).

### Q2. What are the 3 requirements for solving the Critical Section problem?
**Interview Answer:**
1. **Mutual Exclusion:** Only one thread in the critical section at a time.
2. **Progress:** If the critical section is free, waiting threads must make progress without indefinite delay.
3. **Bounded Waiting:** A waiting thread must eventually get a turn (no starvation).

### Q3. Why isn't `counter += 1` thread-safe even though it's a single line of code?
**Interview Answer:**
High-level one-liners compile into multiple CPU/bytecode steps: **Load** the value from memory into a register, **Increment** the register, and **Store** it back to memory. A thread switch can occur between Load and Store, causing two threads to compute from the same stale value and overwrite each other.

### Q4. When would you choose a Spinlock over a regular Mutex?
**Interview Answer:**
Only when the critical section is **extremely short** (a few CPU instructions, shorter than the cost of two OS context switches) AND you are running on a **multi-core processor** where another core holds the lock and will release it within nanoseconds. For everything else—especially anything doing I/O or holding locks longer—a sleeping Mutex is far better because it doesn't burn CPU cycles.

### Q5. What is Compare-And-Swap (CAS), and why do we use it?
**Interview Answer:**
CAS is an atomic CPU instruction: `CAS(address, expected_value, new_value)`. It checks if the memory at `address` still equals `expected_value`; if yes, it updates it to `new_value` in one indivisible hardware step (otherwise it fails and returns the current value so the thread can retry in a loop). It lets us build fast, lock-free counters and mutexes without OS kernel intervention.

### Q6. Can a read-only shared variable cause a race condition?
**Interview Answer:**
No! A race condition requires **concurrent access where at least one thread modifies (writes)** the shared data. If all threads only read immutable data, no synchronization or lock is needed.
