# Most Asked Interview Questions: Memory & Virtual Memory

Use this sheet for **quick 10-minute revision** before OS or Systems/Backend interviews. For detailed diagrams and explanations, check the individual files in this folder:
- [Virtual Memory & Stack vs Heap](./01-Virtual-Memory-and-Stack-vs-Heap.md)
- [Paging, Page Table & TLB](./02-Paging-Page-Table-and-TLB.md)
- [Page Faults & Thrashing](./03-Page-Faults-and-Thrashing.md)
- [LRU & Page Replacement](./04-LRU-and-Page-Replacement.md)
- [Linux OOM Killer & mmap](./05-Linux-OOM-Killer-and-mmap.md)

---

## Part 1: Rapid-Fire One-Liners

1. **Why Virtual Memory?**
   Gives every process an isolated private address space, lets programs exceed physical RAM, simplifies linking/relocation, and enables easy memory sharing / Copy-on-Write.
2. **Stack vs Heap speed?**
   Stack is faster (1 CPU instruction moving Stack Pointer, zero fragmentation, auto-freed); Heap needs dynamic allocator/GC bookkeeping.
3. **What does Paging solve?**
   Fixes **External Fragmentation** completely by dividing virtual memory into fixed-size **Pages** and RAM into equal **Frames**.
4. **What is the TLB?**
   A fast hardware cache inside the MMU storing recent `Virtual Page → Physical Frame` translations to avoid walking Page Tables in RAM.
5. **Minor vs Major Page Fault?**
   Minor = page is already in RAM (no disk I/O); Major = page must be loaded from disk/swap (slow milliseconds!).
6. **What is Thrashing?**
   Active working sets exceed physical RAM, causing continuous Major Page Faults and disk swapping while CPU utilization collapses.
7. **Belady's Anomaly?**
   In FIFO replacement, giving a process *more* RAM frames can cause *more* page faults; **LRU never has this**.
8. **How do real OSes approximate LRU?**
   Using the **Clock (Second-Chance)** algorithm with the hardware `Accessed` (`R`) bit (and Linux's Active/Inactive lists).
9. **How does the Linux OOM Killer pick a victim?**
   Scores processes (`oom_score`, adjusted by `oom_score_adj`) mainly by memory usage and kills the top hog with `SIGKILL` (`-9`).
10. **`mmap` vs `read()`?**
    `mmap` maps Kernel Page Cache pages directly into virtual memory, skipping the extra kernel-to-user memory copy.

---

## Part 2: Tricky Conceptual & Math Questions

### 1. Why doesn't a 64-bit OS use a single flat Page Table?
**Answer:**
A 64-bit address space with 4 KB pages has $2^{52}$ possible virtual pages! Even at 8 bytes per entry, a single flat table per process would require ~**32 Petabytes** of RAM. Multi-level (hierarchical) page tables act like a sparse tree—allocating lower-level tables *only* for virtual regions the process actually uses.

### 2. Calculate Effective Access Time (EAT) with a TLB:
*Suppose TLB access = **10 ns**, RAM access = **100 ns**, TLB Hit Rate = **95%** (1-level Page Table).*
**Answer:**
- **TLB Hit (95%):** `10 ns (TLB) + 100 ns (Data) = 110 ns`
- **TLB Miss (5%):** `10 ns (TLB) + 100 ns (Page Table) + 100 ns (Data) = 210 ns`
- **EAT** = `(0.95 × 110) + (0.05 × 210) = 104.5 + 10.5 = 115 ns`.

### 3. Does `Page Fault` mean my C/Python code crashed?
**Answer:**
No! A normal Page Fault happens constantly during **Demand Paging** (loading program pages lazily, Copy-on-Write, or first touch of `malloc`). A crash only occurs on an *invalid* address or permission violation (**Segmentation Fault / `SIGSEGV`**).

### 4. Why does O(1) LRU Cache need a Doubly Linked List instead of a Singly Linked List?
**Answer:**
When `get(key)` finds a node via the HashMap in O(1), we must remove it from the middle of the list and move it to the front (MRU). Removing an arbitrary node in **O(1)** requires knowing both `node.prev` and `node.next`—a singly linked list would need an O(N) traversal to find `prev`.

### 5. What is the difference between `VIRT` (Virtual Memory) and `RES` (Resident Set Size) in Linux `top` / `htop`?
**Answer:**
- **`VIRT`:** Total virtual address space reserved by the process (including mapped shared libraries, untouched `malloc` regions, and swapped pages). A high `VIRT` does NOT mean high RAM usage!
- **`RES` (RSS):** Actual **physical RAM** currently occupied by this process. Watching `RES` climb endlessly indicates a real memory leak / approaching OOM.

---

## Part 3: Production Linux & Backend Scenarios

### Scenario 1: *"Your Python/Java microservice inside Kubernetes crashes overnight with `Exit Code 137 (OOMKilled)`, even though the host EC2 machine has 32 GB free RAM. Why?"*
**Interview Answer:**
`Exit Code 137` (`128 + 9`) means `SIGKILL` from the kernel **cgroup OOM Killer**. Containers enforce their own cgroup memory limit (e.g., `1 GB`) regardless of host RAM. Either the app has a memory leak (e.g., unbounded in-memory cache/list), loads huge files/DB results into RAM instead of streaming, or worker/JVM heap limits aren't tuned below the container cgroup limit.

### Scenario 2: *"A Linux server feels frozen—SSH commands take 15 seconds, disk I/O (`iostat`) is 100%, yet CPU usage is only 3%. What is happening and how do you fix it?"*
**Interview Answer:**
This is classic **Thrashing**. Active processes need more RAM than physically available, so they spend all their time blocked on slow **Major Page Faults** swapping pages to/from disk instead of running on CPU.
- **Immediate fix:** Kill or scale down heavy memory-hogging processes (check `top` sorted by `RES` and `vmstat` `si`/`so` swap-in/swap-out rates).
- **Long-term fix:** Add RAM, cap worker/thread pools, or configure cgroup memory limits.

### Scenario 3: *"You are building a read-heavy key-value storage engine (like LMDB/SQLite) or serving multi-GB immutable ML model weights across 4 worker processes on one machine. Would you load with `read()` or `mmap()`?"*
**Interview Answer:**
Use **`mmap()` (`MAP_SHARED` or read-only mapping)**! Because all 4 worker processes map the **exact same Kernel Page Cache physical frames**, you don't waste 4× RAM duplicating a 10 GB model file per worker, you skip extra user-space buffer copies, and the OS transparently pages hot chunks in and evicts cold chunks under memory pressure.

### Scenario 4: *"Why does running a 20 GB sequential table backup on a database server sometimes ruin live API latency even though the DB fits hot indexes in 8 GB RAM?"*
**Interview Answer:**
**Cache / LRU Scan Pollution!** A pure LRU cache (in OS page cache or DB buffer pool) sees 20 GB of cold backup pages streamed sequentially and evicts all 8 GB of hot API indexes to make room for pages read only once. Fix by bypassing page cache (`O_DIRECT` for backups) or using scan-resistant replacement like Linux's **Active/Inactive lists** or DB **2Q/LRU-K**.
