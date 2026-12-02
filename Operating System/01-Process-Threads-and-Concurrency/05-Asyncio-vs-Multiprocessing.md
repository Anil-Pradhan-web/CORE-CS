# `asyncio` vs `multiprocessing` (and `threading`)

## 1. 30-Second Interview Answer
> *"`asyncio` uses a single thread and an event loop with cooperative multitasking (`async`/`await`) to handle thousands of I/O-bound tasks with very low memory overhead. `multiprocessing` spawns multiple OS processes—each with its own Python interpreter and GIL—to achieve true multi-core parallelism for CPU-bound tasks."*

---

## 2. How `asyncio` Works

`asyncio` is **single-threaded, single-process concurrency** driven by an **Event Loop**.

### Simple Analogy (Waiter vs Multiple Waiters)
- **Synchronous:** One waiter takes Table 1's order, stands idle in the kitchen for 10 minutes waiting for food, serves Table 1, and *only then* walks to Table 2.
- **`asyncio`:** One smart waiter takes Table 1's order, hands it to the kitchen (`await`), and immediately takes Table 2's order, Table 3's order, etc. Whenever the kitchen rings a bell (I/O ready via OS `epoll`/`kqueue`), the waiter serves that table!

### Key Mechanics
- **`async def`**: Defines a **coroutine** (a function that can pause and resume).
- **`await`**: Tells the Event Loop: *"I'm waiting on I/O here—pause me and run other ready tasks until my I/O completes."*
- **Cooperative Multitasking**: Tasks **voluntarily yield control** at `await` points. There is NO OS thread switching overhead and NO race conditions between `await` points!
- **Under the hood:** Uses OS non-blocking I/O multiplexing (`epoll` on Linux, `kqueue` on macOS, `IOCP` on Windows).

```text
Single Thread + Event Loop:
  Task A: [start] --await network--> (paused)             --resumes--> [done]
  Task B:            [start] --await DB--> (paused)                    --resumes--> [done]
  Task C:                       [start] --await file--> (paused) ...
```

### Biggest `asyncio` Trap
If a coroutine executes a **blocking call** (like `time.sleep(5)` or `requests.get(url)`) or a **heavy CPU loop** without `await`, it **freezes the entire event loop**—nobody else makes progress!

---

## 3. How `multiprocessing` Works

`multiprocessing` spawns **separate OS processes**.

### Key Mechanics
- Each child process gets its **own memory space, own Python interpreter, and its own GIL**.
- **Preemptive Multitasking:** The OS kernel schedules processes across **different CPU cores** simultaneously → **true parallelism**.
- **Communication:** Because memory is not shared, data passed through `Queue`, `Pipe`, or `Pool.map` must be **serialized (`pickle`)** and copied over IPC (or placed explicitly in `multiprocessing.shared_memory`).
- **Process Start Methods (`fork` vs `spawn`):**
  - Linux defaults to **`fork`** (fast, copies parent memory via Copy-on-Write).
  - Windows and macOS default to **`spawn`** (starts a fresh Python interpreter and re-imports the script—which is why `if __name__ == "__main__":` is mandatory on Windows/macOS to avoid infinite recursive spawning!).

---

## 4. Where Does `threading` Fit? (The Complete Trio)

| Feature | `asyncio` | `threading` | `multiprocessing` |
| :--- | :--- | :--- | :--- |
| **Best For** | **High-scale I/O-bound** (1,000s of network calls, WebSockets, FastAPI) | **I/O-bound with blocking/sync libraries** (e.g., `requests`, `sqlite3`) | **CPU-bound** (math, ML preprocessing, video/image crunching) |
| **Execution Model** | Single process, **1 thread**, Event Loop | Single process, **multiple OS threads** | **Multiple OS processes** |
| **Multitasking Type** | **Cooperative** (switches at `await`) | **Preemptive** (OS switches threads) | **Preemptive** (OS schedules across cores) |
| **Uses Multiple CPU Cores?** | No (1 core) | No for Python bytecode (limited by GIL) | **Yes — true parallelism** |
| **Memory Overhead** | Very low (~few KB per coroutine) | Medium (~MB stack per thread) | High (separate Python interpreter per process) |
| **Creation / Switch Cost** | Tiny (user-space switch) | Medium (OS thread switch) | High (OS process creation + IPC) |
| **Data Sharing** | Direct in-process memory (much safer between `await`s) | Direct shared memory (needs `Lock`!) | No direct sharing (needs `Queue`/`Pipe` + `pickle`, or `shared_memory`) |
| **Scale Limit** | Easily **10,000+** concurrent tasks | Hundreds to ~few thousand threads | Typically **~= number of CPU cores** (`os.cpu_count()`) |

---

## 5. Clean Python Code Examples

### A. `asyncio` (Concurrent I/O)
```python
import asyncio
import time

async def fetch_data(task_id: int) -> str:
    print(f"Start task {task_id}")
    await asyncio.sleep(2)  # Non-blocking I/O wait; yields to event loop
    return f"Result {task_id}"

async def main():
    start = time.perf_counter()
    # Run 3 I/O tasks concurrently on 1 thread (~2s total, NOT 6s!)
    results = await asyncio.gather(
        fetch_data(1),
        fetch_data(2),
        fetch_data(3),
    )
    print(results, f"Elapsed: {time.perf_counter() - start:.2f}s")

asyncio.run(main())
```

### B. `multiprocessing` (Parallel CPU Work)
```python
from concurrent.futures import ProcessPoolExecutor
import time

def heavy_cpu_task(n: int) -> int:
    return sum(i * i for i in range(n))

if __name__ == "__main__":  # Mandatory on Windows/macOS (spawn)
    start = time.perf_counter()
    inputs = [10_000_000, 10_000_000, 10_000_000, 10_000_000]

    with ProcessPoolExecutor() as pool:
        results = list(pool.map(heavy_cpu_task, inputs))

    print(f"Computed {len(results)} tasks in {time.perf_counter() - start:.2f}s")
```

### C. Pro Pattern: Combining `asyncio` + `multiprocessing` (Hybrid)
Suppose a FastAPI/`asyncio` server handles thousands of HTTP requests, and one endpoint needs heavy CPU crunching without freezing the event loop:
```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def heavy_cpu(n: int) -> int:
    return sum(i * i for i in range(n))

async def handle_request(pool: ProcessPoolExecutor, n: int) -> int:
    loop = asyncio.get_running_loop()
    # Offload CPU task to a separate process without blocking the event loop
    return await loop.run_in_executor(pool, heavy_cpu, n)
```

---

## 6. Quick Decision Guide (Which One Should I Pick?)

```text
Is your task CPU-bound or I/O-bound?
  |
  +-- CPU-bound (math, loops, parsing, compression)
  |     --> Use `multiprocessing` (or C-extension like NumPy)
  |
  +-- I/O-bound (HTTP APIs, DB queries, sockets, files)
        |
        +-- Does your library support async (`aiohttp`, `httpx`, `asyncpg`)?
        |     |-- YES & high concurrency needed --> Use `asyncio`
        |     |-- NO (blocking sync library like `requests`) --> Use `threading` (`ThreadPoolExecutor`)
```

---

## 7. Most Asked Interview Questions & Answers

### Q1. When would you choose `asyncio` over `multiprocessing` (and vice versa)?
**Interview Answer:**
Choose **`asyncio`** for **I/O-bound** workloads where the app spends most of its time waiting on networks, APIs, or databases and needs high concurrency (thousands of connections) with minimal RAM. Choose **`multiprocessing`** for **CPU-bound** workloads where you need multiple CPU cores to compute in parallel and bypass CPython's GIL.

### Q2. What is the difference between Cooperative (`asyncio`) and Preemptive (`threading`/`multiprocessing`) multitasking?
**Interview Answer:**
In **cooperative multitasking**, a task holds the CPU until it voluntarily yields control (at `await`). In **preemptive multitasking**, the OS kernel decides when to pause a task—forcing a switch at any instruction boundary when its time slice expires or a higher-priority task arrives.

### Q3. Why can `asyncio` easily handle 10,000 concurrent connections when 10,000 OS threads would struggle?
**Interview Answer:**
Each OS thread requires kernel bookkeeping and its own call stack (often 1–8 MB of virtual memory), plus expensive kernel context switching. An `asyncio` coroutine is a lightweight Python object (~a few KB) running inside **one** thread, and the OS checks thousands of sockets efficiently in a single syscall (`epoll`/`kqueue`).

### Q4. What happens if you call `time.sleep(5)` or `requests.get()` inside an `async def` function?
**Interview Answer:**
`time.sleep()` and `requests.get()` are **synchronous blocking calls**—they do not `await` or yield to the event loop. Calling them inside `async def` blocks the single event loop thread, stalling *every* other coroutine for 5 seconds. Fix it by using async alternatives (`await asyncio.sleep(5)`, `httpx.AsyncClient` / `aiohttp`) or running the blocking function via `await asyncio.to_thread(...)`.

### Q5. Why is `if __name__ == "__main__":` required in Python `multiprocessing`?
**Interview Answer:**
On Windows and macOS, `multiprocessing` uses the **`spawn`** start method, which launches a fresh Python interpreter and *imports* your main script to load the target function. Without the `if __name__ == "__main__":` guard, each child process would run the top-level pool/process creation code again, causing an infinite spawning crash (`RuntimeError`).

### Q6. Why is passing large data in `multiprocessing` slower than in `threading`?
**Interview Answer:**
Threads share the same memory space, so passing a big list or dict is just passing a pointer. Processes have isolated memory, so `multiprocessing` must **serialize (`pickle`)** objects into bytes, send them over an OS pipe/queue, and **deserialize (`unpickle`)** them in the child process—which adds CPU and memory overhead (unless you explicitly use `multiprocessing.shared_memory`).

### Q7. Can `asyncio` and `multiprocessing` be used together?
**Interview Answer:**
Yes—that's a very common production architecture! For example, web servers like **Uvicorn/Gunicorn** run multiple worker *processes* (to utilize all CPU cores), and each worker runs an `asyncio` *event loop* (to handle thousands of concurrent I/O requests). Or inside one async app, you can offload occasional CPU-heavy tasks using `loop.run_in_executor(ProcessPoolExecutor(), ...)`.
