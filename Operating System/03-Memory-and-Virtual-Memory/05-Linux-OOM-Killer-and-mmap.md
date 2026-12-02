# Linux OOM Killer & `mmap`

## 1. 30-Second Interview Answers

- **Linux OOM Killer:** *"When physical RAM and swap are completely exhausted, the Linux kernel runs the Out-Of-Memory (OOM) Killer to save the system from crashing. It scores running processes based on memory usage (`oom_score` + `oom_score_adj`) and immediately terminates the top-scoring memory hog using `SIGKILL` (`kill -9`) to free up RAM."*
- **`mmap`:** *"`mmap()` is a system call that maps a file on disk—or an anonymous zero-filled RAM region—directly into a process's virtual address space. Accessing the file then works like reading an in-memory array via Demand Paging, eliminating the extra `read()`/`write()` copy between kernel page cache and user buffers."*

---

## 2. Linux OOM Killer (Out-Of-Memory Killer)

### Why Can OOM Happen *After* `malloc()` Already Succeeded?
Because Linux uses **Memory Overcommit** + **Demand Paging**:
1. When your app calls `malloc(2 GB)`, Linux only reserves 2 GB of *virtual* addresses (`Present = 0`) and happily returns a valid pointer!
2. Physical RAM frames are only assigned lazily when your code **writes** to those pages.
3. If multiple processes promise more memory than physical RAM + Swap—and actually touch it—the kernel runs out of free frames and invokes the **OOM Killer**!

### How Does Linux Choose Which Process to Kill?
Every process has an **`oom_score`** (visible at `/proc/<pid>/oom_score`):
- Base score is roughly proportional to the **percentage of total RAM + swap** the process consumes (`RSS`).
- Tunable via **`/proc/<pid>/oom_score_adj`** (from `-1000` to `+1000`):
  - **`-1000`:** Completely immune from OOM Killer (used for critical system daemons like `sshd` or kernel helpers).
  - **`+1000`:** Kill this process first under memory pressure.
- Once the kernel picks the highest-scoring victim, it sends **`SIGKILL` (`kill -9`)**—which cannot be caught or ignored—and logs `"Out of memory: Killed process ..."` in `dmesg`.

### Production & Docker/Kubernetes Tie-In: Exit Code `137`
- Inside Docker or Kubernetes, each container gets a strict **cgroup memory limit** (e.g., `512Mi`).
- Even if the physical host server has 60 GB of free RAM, if your Python/Java container crosses its `512Mi` cgroup limit, the **cgroup OOM Killer** kills your process with `SIGKILL` (`128 + 9 = Exit Code 137` / `OOMKilled`)!
- **Real cause:** Usually either a memory leak, reading a massive file/query entirely into memory instead of streaming, or setting JVM/worker pool limits larger than the container limit.

---

## 3. `mmap` (Memory-Mapped I/O & Memory Allocation)

### Normal `read()` vs `mmap()`

```text
Normal read() Path (Extra CPU Copy!):
[ Disk File ] ---> [ Kernel Page Cache ] ===(CPU copy)===> [ User-Space Buffer ]

mmap() Path (Zero Extra User-Kernel Copy!):
[ Disk File ] ---> [ Kernel Page Cache ] <--- Directly mapped into Process Virtual Address Space!
                                                (Process reads/writes via normal pointers!)
```

### Two Main Uses of `mmap()`
1. **File-Backed Mapping:** Maps a file on disk into virtual memory. Pages load lazily on Page Faults, and dirty pages are written back to disk by the OS (or explicitly via `msync()`).
   - **Used by:** Loading executables & shared libraries (`.so`), databases (SQLite, LMDB, RocksDB), high-speed log readers.
2. **Anonymous Mapping (`MAP_ANONYMOUS`):** Not backed by any file—just gives zero-filled RAM pages.
   - **Used by:** `malloc()` itself! In Linux `glibc`, small allocations use `brk`/`sbrk` (growing the Heap), while **large allocations (typically ≥ 128 KB)** use `mmap(MAP_ANONYMOUS)` so `free()` can immediately return that memory back to the OS (`munmap`)!

### Crucial Distinction: `MAP_SHARED` vs `MAP_PRIVATE`

| Flag | What Happens When Process Writes? | Visible to Other Processes / Disk? | Common Use Case |
| :--- | :--- | :--- | :--- |
| **`MAP_SHARED`** | Writes modify the shared physical pages directly | **Yes** — visible to other processes mapping it, and synced to file | **Shared Memory IPC**, memory-mapped databases |
| **`MAP_PRIVATE`** | Triggers **Copy-on-Write (CoW)** — kernel clones the modified page privately | **No** — file on disk and other processes remain untouched | Shared libraries (`.so`), `fork()`, private data |

### Clean Python Example (`mmap`)
```python
import mmap

# Read a huge file without loading the entire file into a Python bytes object at once
with open("large_log.txt", "r+b") as f:
    with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
        # Slices and searches work like in-memory bytes, paged in lazily by the OS!
        pos = mm.find(b"ERROR")
        print("First ERROR at byte offset:", pos)
```

---

## 4. `mmap` Trade-Offs (When NOT to Use It)

- **Pros:** Zero extra user/kernel buffer copy, fast random access in multi-GB files, automatic OS page-cache sharing across processes.
- **Cons:**
  - **Hard error handling:** If disk fails or another process truncates the mapped file, reading that memory raises **`SIGBUS`** (crashes your app!) instead of returning a clean `-1` error code like `read()`.
  - **Setup cost:** Creating/destroying `mmap` regions requires syscall + TLB shootdown overhead—for tiny files (a few KB), plain `read()` is often faster.

---

## 5. Most Asked Interview Questions & Answers

### Q1. What is the Linux OOM Killer and how does it decide which process to kill?
**Interview Answer:**
The OOM Killer is a kernel safeguard triggered when physical RAM and swap run out. It scores every candidate process using `oom_score` (mostly based on how much RAM/swap it consumes, adjusted by `oom_score_adj`) and sends an uncatchable `SIGKILL` to the highest-scoring process so the rest of the OS stays alive.

### Q2. Why can a Linux process get OOM-killed long after `malloc()` returned a valid pointer?
**Interview Answer:**
Because of **overcommit and demand paging**. `malloc()` only reserves *virtual* address space without allocating physical RAM frames immediately. The OS only assigns physical RAM lazily as pages are written; if total memory touched across processes exceeds RAM + swap, the OOM killer triggers during a page fault.

### Q3. What does Docker/Kubernetes `Exit Code 137 (OOMKilled)` mean?
**Interview Answer:**
`137` equals `128 + 9`, meaning the process was killed by `SIGKILL` (`9`). In containers, it usually means the container exceeded its cgroup memory limit, causing the kernel's cgroup OOM killer to terminate the main process—even if the underlying host machine still had spare RAM.

### Q4. How does `mmap` differ from `read()` / `write()`, and why is it often faster for large files?
**Interview Answer:**
Standard `read()` copies file data from disk into the Kernel Page Cache, and then performs a **second CPU copy** into your process's user-space buffer. `mmap()` maps the Kernel Page Cache pages directly into your process's virtual address space, avoiding that extra copy and letting you access file offsets via pointers with lazy demand paging.

### Q5. Explain `MAP_SHARED` vs `MAP_PRIVATE` in `mmap`.
**Interview Answer:**
- **`MAP_SHARED`:** Modifications go straight to the underlying shared pages, making writes visible to other processes mapping the same region and persisting them to disk (ideal for Shared Memory IPC).
- **`MAP_PRIVATE`:** Uses **Copy-on-Write**—all processes share read-only pages initially, and if one writes, the OS makes a private copy of just that page without affecting the file or other processes.

### Q6. How does `malloc()` use `mmap()` internally?
**Interview Answer:**
In `glibc`, `malloc()` uses `brk`/`sbrk` to extend the traditional Heap for small allocations, and calls **`mmap(MAP_ANONYMOUS)`** for large allocations (above ~128 KB). The big advantage is that when you `free()` a large `mmap` block, `munmap()` returns that physical RAM immediately back to the OS instead of keeping it trapped inside the heap!
