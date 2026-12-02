# Most Asked Interview Questions: Process, Threads & Concurrency

Use this sheet for **last-minute 10-minute revision** before any OS or Backend/Python interview. For deep explanations, check the individual notes in this folder:
- [Process vs Thread](./01-Process-vs-Thread.md)
- [PCB & Context Switching](./02-PCB-and-Context-Switching.md)
- [IPC: Pipes, Shared Memory & Sockets](./03-IPC-Pipes-Shared-Memory-Sockets.md)
- [Python GIL](./04-Python-GIL.md)
- [asyncio vs multiprocessing](./05-Asyncio-vs-Multiprocessing.md)

---

## Part 1: Rapid-Fire One-Liners

1. **Concurrency vs Parallelism?**
   Concurrency is handling multiple tasks by interleaving them (works on 1 core). Parallelism is running multiple tasks at the exact same instant (requires multiple cores).
2. **Process vs Thread?**
   A process is an isolated running program with its own address space; a thread is a lightweight execution unit inside a process sharing its heap/code/files while keeping a private stack and registers.
3. **What is inside a PCB?**
   PID, process state, program counter, CPU registers, scheduling priority, memory page table pointer, and open file descriptors—stored in kernel memory.
4. **Fastest context switch: Process or Thread?**
   Thread (within the same process), because it stays in the same virtual memory space and avoids switching page tables / flushing the TLB.
5. **Fastest IPC mechanism?**
   Shared Memory, because processes read/write directly in shared physical RAM with zero kernel copying per message (but requires manual synchronization).
6. **Anonymous Pipe vs Named Pipe?**
   Anonymous pipes work only between related processes (`fork`); Named pipes (`mkfifo`) have a filesystem path so unrelated processes on the same host can use them.
7. **UNIX Domain Socket vs TCP `localhost`?**
   UNIX Domain Sockets bypass the TCP/IP network stack (no routing, headers, checksums), making them faster for same-machine IPC.
8. **Why does Python have a GIL?**
   To protect CPython's reference-counting memory management from race conditions without adding expensive per-object locks.
9. **Does Python `threading` speed up CPU-bound code?**
   No—the GIL allows only one thread to run Python bytecode at a time. Use `multiprocessing` (or C extensions like NumPy) for CPU-bound parallelism.
10. **When to use `asyncio` vs `multiprocessing`?**
    `asyncio` for high-concurrency I/O-bound tasks; `multiprocessing` for multi-core CPU-bound tasks.

---

## Part 2: Tricky Conceptual Questions ("Why?" & Edge Cases)

### 1. What happens when `fork()` is called in UNIX/Linux, and what does it return?
**Answer:**
`fork()` creates a new child process that is an almost exact copy of the parent. It is called **once** by the parent, and **returns twice**:
- Returns **`0`** inside the **child process** (so the child knows it is the child, and can find its parent via `getppid()`).
- Returns the **child's positive PID** inside the **parent process** (so the parent can track/wait for the child).
- Returns **`-1`** on failure.

### 2. If `fork()` copies the whole parent process, isn't that super slow and memory-hungry?
**Answer:**
Modern OSes avoid copying RAM immediately using **Copy-on-Write (CoW)**. Right after `fork()`, parent and child share the exact same physical memory pages marked **read-only**. The kernel only copies an actual 4KB memory page if either process tries to **write** to it. This makes `fork()` (especially followed by `exec()`) very fast and memory-efficient.

### 3. Why does a thread have a private stack, and can one thread crash all others?
**Answer:**
Each thread executes its own chain of function calls with its own local variables, so sharing a stack would corrupt call frames immediately. Yes—because threads share the same process address space and fault signals target the process, an unhandled segmentation fault in one thread crashes the **entire process** and all its threads.

### 4. What is the difference between a Mode Switch and a Context Switch?
**Answer:**
A **mode switch** shifts CPU privilege between User Mode and Kernel Mode while staying in the *same* thread/process (e.g., making a `read()` syscall). A **context switch** saves one process/thread's execution context and switches the CPU to a *different* process/thread—which always uses kernel mode and additionally incurs scheduler, cache, and (for processes) TLB penalties.

### 5. Is Python code automatically thread-safe because of the GIL?
**Answer:**
**No!** The GIL only serializes CPython's internal bytecode steps. Compound Python statements like `count += 1` or `if key not in d: d[key] = 1` execute across multiple bytecodes, and CPython can switch threads right in the middle—causing race conditions. Always use `threading.Lock` when mutating shared state across threads.

### 6. Can `asyncio` run across multiple CPU cores?
**Answer:**
By itself, no—an `asyncio` event loop runs inside **one single thread on one core**. To use multiple CPU cores with `asyncio`, run multiple worker processes (e.g., Gunicorn/Uvicorn workers) or offload CPU work via `loop.run_in_executor(ProcessPoolExecutor(), ...)`.

### 7. Why is a Zombie process bad if it uses zero CPU?
**Answer:**
Even though a zombie process has exited and freed its RAM, it still occupies an entry (PID slot) in the OS process table until its parent calls `wait()`. If a long-running parent process repeatedly spawns children and never reaps them, it can exhaust the OS PID limit (`pid_max`), preventing new processes from starting!

---

## Part 3: Scenario & System Design Interview Questions

### Scenario 1: *"Our Python service runs on an 8-core server, uses 8 threads for heavy data processing, yet `htop` shows total CPU stuck at ~12.5% (1 core). Why, and how do you fix it?"*
**Interview Answer:**
100% / 8 cores = **12.5%**. Because of the **CPython GIL**, only 1 thread can execute Python bytecode at a time, so all 8 threads are serialized onto the equivalent of a single CPU core!
- **Fix:** Replace `threading` with **`multiprocessing` / `ProcessPoolExecutor`** (so each worker gets its own Python interpreter and GIL across all 8 cores), or move the heavy computation into a GIL-releasing C/Rust/NumPy routine.

### Scenario 2: *"You need to scrape 5,000 web pages and then run heavy CPU-bound HTML parsing / ML inference on each response in Python. How do you design it?"*
**Interview Answer:**
Combine **I/O concurrency + CPU parallelism**:
1. Use **`asyncio`** (with `aiohttp` / `httpx` and a semaphore to rate-limit concurrent requests) to fetch the 5,000 pages concurrently with minimal memory.
2. Push downloaded HTML payloads into a **`ProcessPoolExecutor`** (`loop.run_in_executor(...)` sized to `os.cpu_count()`) to parse and run ML inference in parallel across all CPU cores without blocking the event loop.

### Scenario 3: *"Two separate processes on the same Linux server need to stream 4K video frames with microsecond latency. Would you use Pipes, TCP Sockets, or Shared Memory?"*
**Interview Answer:**
**Shared Memory (`shm_open` + `mmap`)**, paired with a synchronization primitive (like a POSIX Semaphore or ring-buffer atomic index, or passing notifications over a lightweight pipe/eventfd). Video frames are huge—TCP sockets or pipes would waste massive CPU copying megabytes through the kernel every frame, whereas Shared Memory gives zero-copy access.

### Scenario 4: *"We bumped our backend worker thread pool from 32 threads to 2,000 threads, and response latency got WORSE. Why?"*
**Interview Answer:**
1. **Context Switch Thrashing:** With way more active threads than CPU cores, the OS burns CPU cycles constantly saving/restoring contexts and suffering L1/L2/L3 cache misses.
2. **Memory Bloat:** 2,000 threads × multi-MB thread stacks consume gigabytes of RAM, causing memory pressure/paging.
3. **Lock Contention:** More threads competing for shared locks/DB pools causes convoying.
- **Fix:** Size CPU thread pools near `CPU cores` (or `cores + small buffer`), and for high-concurrency I/O, switch to an **event-loop model (`asyncio`, Node.js, Netty)** or lightweight coroutines (Go goroutines).
