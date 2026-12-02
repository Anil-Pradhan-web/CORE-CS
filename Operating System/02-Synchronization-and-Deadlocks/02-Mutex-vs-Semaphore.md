# Mutex vs Semaphore

## 1. 30-Second Interview Answers

- **Mutex:** *"A Mutex (Mutual Exclusion lock) is a locking mechanism with ownership: only one thread can acquire the lock to enter a critical section, and **only the thread that locked it can unlock it**."*
- **Semaphore:** *"A Semaphore is a signaling mechanism based on an integer counter (`wait()` decrements, `signal()` increments). A Counting Semaphore lets up to `N` threads access a pool of resources, while a Binary Semaphore (`0` or `1`) is mainly used for thread-to-thread signaling without strict ownership."*

---

## 2. Mutex (Ownership & Protection)

### Simple Analogy: Bathroom Key
- There is **1 bathroom** (Critical Section) and **1 key** (Mutex).
- You take the key, lock the door from inside, finish your work, and **you** bring the key back and unlock it.
- Nobody else can take your key or unlock the door while you are inside.

### Key Properties of a Mutex
1. **Strict Ownership:** Only the thread that called `lock()` can call `unlock()`.
2. **Binary State:** Either **Locked** or **Unlocked** (`1` resource).
3. **Purpose:** Protecting shared data / critical sections (Mutual Exclusion).
4. **Priority Inheritance Support:** Many OS mutexes can temporarily boost a low-priority lock-holder's priority if a high-priority thread is waiting on it (preventing *Priority Inversion*).

---

## 3. Semaphore (Counter & Signaling)

### Simple Analogy: Parking Lot with `N` Spots
- Suppose a parking lot has **3 spots** (`Semaphore(3)`).
- Each car entering calls **`wait()`** (also called `P()` or `acquire()`):
  - If counter > 0 → decrement counter (`3 → 2`) and enter!
  - If counter == 0 → wait (block) until someone leaves.
- Each car leaving calls **`signal()`** (also called `V()` or `release()`):
  - Increment counter (`0 → 1`) and wake up one waiting car.

### Two Types of Semaphores
1. **Counting Semaphore (`0` to `N`):**
   Used to limit concurrent access to a pool of `N` identical resources (e.g., max 5 concurrent DB connections or max 10 concurrent API downloads).
2. **Binary Semaphore (`0` or `1`):**
   Used primarily for **signaling / ordering** between two threads:
   - Start semaphore at `0`.
   - Thread B calls `wait()` (blocks because value is `0`).
   - Thread A finishes preparing data and calls `signal()` (value becomes `1`, waking Thread B!).
   - Notice: **Thread A didn't lock it—Thread B called `wait()` and Thread A called `signal()`!**

```text
Signaling with Binary Semaphore (initial = 0):

Thread A (Initializer)                      Thread B (Worker)
------------------------                    ------------------------
1. Load config into memory                  1. sem.wait()  <-- blocks (count = 0)
2. sem.signal()  (count: 0 -> 1)            2. (Wakes up! Now config is guaranteed ready!)
                                            3. Process requests safely
```

---

## 4. The #1 Interview Comparison: Mutex vs Binary Semaphore

Interviewers **almost always** ask: *"If a Binary Semaphore only takes values 0 and 1, isn't it the same as a Mutex?"*

**Answer: NO! Here is why:**

| Dimension | Mutex | Semaphore (Binary or Counting) |
| :--- | :--- | :--- |
| **Core Mechanism** | **Locking** mechanism (owns the resource) | **Signaling** mechanism (integer counter) |
| **Ownership** | **Yes** — only the thread that locked it can unlock it | **No** — Thread A can call `wait()`, and a completely different Thread B can call `signal()` |
| **Initial / Range** | Locked / Unlocked (1 resource) | `0..1` (Binary) or `0..N` (Counting) |
| **Main Purpose** | Protect a Critical Section from race conditions | Limit concurrent access to `N` slots, or coordinate execution order (`A before B`) |
| **Priority Inheritance** | Supported by OS mutexes (solves Priority Inversion) | Usually not supported (because there is no defined "owner" thread to boost!) |
| **Recursive Locking** | Available via Reentrant Mutex (`RLock`) | Not applicable |

---

## 5. Bonus Concepts: Reentrant Lock (`RLock`) & Condition Variable

### A. Reentrant / Recursive Mutex (`threading.RLock`)
- What happens if Thread A acquires a **normal Mutex** inside `outer()`, and `outer()` calls `inner()`, which tries to acquire the **same Mutex** again?
  - **Self-deadlock!** Thread A blocks waiting for itself to release the lock!
- An **`RLock` (Reentrant Lock)** tracks the **owner thread ID + lock count**: the *same thread* can acquire it multiple times (count goes `1 → 2`), and it only becomes free when released the same number of times (`2 → 1 → 0`).

### B. Condition Variable (Wait Until a Condition Is True)
- Used alongside a Mutex when a thread needs to wait for a specific **state** (e.g., *"queue is non-empty"*) without busy-waiting.
- Operations: `wait(lock)` (atomically releases lock & sleeps; reacquires lock when woken!) and `notify()` / `notify_all()`.
- **Interview rule:** Always check the condition inside a **`while` loop**, NOT an `if` statement:
  ```python
  with cond:
      while queue_is_empty():  # NEVER 'if'! Guards against spurious wakeups
          cond.wait()
  ```
  *Why?* Because of **spurious wakeups** (OS may wake a thread even if the condition wasn't met, or another consumer grabbed the item right before this thread got the lock!).

---

## 6. Clean Python Example: Limiting Concurrency with Semaphore

```python
import threading
import time

# Allow at most 3 threads to hit an external API at the same time
api_limiter = threading.Semaphore(3)

def call_api(worker_id: int) -> None:
    with api_limiter:  # wait() on enter, signal() on exit
        print(f"Worker {worker_id} calling API...")
        time.sleep(1)

threads = [threading.Thread(target=call_api, args=(i,)) for i in range(10)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

---

## 7. Most Asked Interview Questions & Answers

### Q1. What is the difference between a Mutex and a Semaphore?
**Interview Answer:**
A **Mutex** is a locking mechanism with **strict ownership**—only one thread can hold it to protect a critical section, and only that same thread can release it. A **Semaphore** is a counter-based signaling mechanism **without ownership**—any thread can call `signal()` to increment the counter, allowing up to `N` threads into a resource pool or coordinating execution order between threads.

### Q2. Is a Binary Semaphore identical to a Mutex?
**Interview Answer:**
No. Even though both restrict a single slot (`0` or `1`), a Mutex enforces **ownership** (only the locker can unlock it) and supports features like priority inheritance. A Binary Semaphore has **no ownership**—one thread can block on `wait()` and another thread can wake it via `signal()`, making it ideal for producer-consumer signaling rather than pure mutual exclusion.

### Q3. What is Priority Inversion, and how does a Mutex fix it?
**Interview Answer:**
**Priority Inversion** happens when a **Low-priority** thread holds a lock needed by a **High-priority** thread, and a **Medium-priority** thread keeps preempting the Low-priority thread—effectively stalling the High-priority thread behind a Medium one! (Famous real-world bug: NASA Mars Pathfinder reset repeatedly because of this!)
- **Fix (Priority Inheritance):** Since a **Mutex** knows which thread owns it, the OS temporarily boosts the Low-priority owner's priority up to the High-priority waiter's level so it finishes quickly and releases the lock.

### Q4. When should you use a Reentrant Lock (`RLock`) instead of a standard Lock?
**Interview Answer:**
When a thread holding a lock might re-enter code (such as recursive functions or calling another helper method on the same class) that tries to acquire the **same lock**. A standard non-reentrant lock would immediately self-deadlock; an `RLock` allows re-entry by the same owner thread and tracks acquisition depth.

### Q5. Why must `condition_variable.wait()` always be inside a `while` loop instead of an `if` statement?
**Interview Answer:**
Two reasons: (1) **Spurious wakeups**—OS primitives can occasionally wake a waiting thread without a real `notify()`, and (2) **Stolen condition**—between the time `notify()` fires and this thread reacquires the mutex, another thread may have already consumed the item and made the condition false again. A `while` loop safely re-checks the condition before proceeding.
