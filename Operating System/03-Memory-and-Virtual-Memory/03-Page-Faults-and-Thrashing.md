# Page Faults & Thrashing

## 1. 30-Second Interview Answers

- **Page Fault:** *"A page fault is a hardware trap raised when a process accesses a valid virtual memory page that isn't currently mapped in physical RAM (`Present bit = 0`). It is NOT an error—the OS pauses the process, loads or maps the page into RAM, updates the Page Table, and seamlessly restarts the instruction."*
- **Thrashing:** *"Thrashing happens when physical RAM is so overcommitted that the active memory needed by running processes exceeds available RAM frames. The OS spends almost all its time constantly swapping pages back and forth between RAM and disk instead of executing actual program instructions, causing CPU utilization to crash."*

---

## 2. Demand Paging (Why Page Faults Exist)

When you launch a 200 MB program, the OS does **NOT** load all 200 MB into RAM upfront—you might only use 15 MB of it right away!

With **Demand Paging**, the OS sets up the Page Table entries with `Present = 0` and loads each 4 KB page **lazily** only when the CPU first tries to read or execute it.

---

## 3. Minor vs Major Page Fault vs Segmentation Fault

Interviewers love asking the difference between these three!

| Event | Is Page in RAM? | Needs Disk I/O? | Speed | Example |
| :--- | :--- | :--- | :--- | :--- |
| **Minor (Soft) Page Fault** | **Yes** (or lazy zero-page) | **No** | Fast (microseconds) | Mapping a shared library (`libc.so`) already in RAM, or first write to `malloc()` memory / Copy-on-Write page |
| **Major (Hard) Page Fault** | **No** | **Yes** (disk / SSD / swap) | **Very Slow** (milliseconds) | Reading an uncached file block or bringing a swapped-out page back from disk |
| **Segmentation Fault (`SIGSEGV`)** | Invalid address / violation | N/A | **Process Crashes** | Dereferencing `NULL`, out-of-bounds access, or writing to read-only code memory |

---

## 4. Step-by-Step: What Happens on a Page Fault?

```text
CPU accesses Virtual Addr (Page P)
        |
        v
[ Page Table Check: Present == 0 ] ---> Trap to OS Kernel (Page Fault Handler)
                                                |
                                                v
                                     Is Virtual Addr valid in VMA?
                                       /                   \
                                     NO                    YES
                                     /                       \
                                    v                         v
                          Kill process (SIGSEGV)     Find free RAM frame
                                                     (If full: evict victim page!)
                                                              |
                                                              v
                                                     If Major fault: load page from Disk/Swap
                                                     (Process sleeps while other tasks run)
                                                              |
                                                              v
                                                     Update Page Table (PFN + Present=1)
                                                              |
                                                              v
                                                     Restart the exact faulting instruction!
```

### Key Detail: Step 6 (Restart Instruction)
Once the OS loads the page into RAM and updates the Page Table, it **re-runs the exact CPU instruction** that failed—this time it succeeds as a normal RAM hit!

---

## 5. Thrashing & The Working Set Model

### How Thrashing Happens (The Death Spiral)
Suppose you have **4 GB RAM**, and open 10 heavy apps whose combined active memory is **8 GB**:
1. Process A needs Page 5 → RAM is full → OS evicts Process B's Page 9 to swap.
2. Process B gets scheduled → immediately page-faults on Page 9 → OS evicts Process C's Page 2.
3. Process C gets scheduled → immediately page-faults on Page 2 → evicts Process A's Page 5!
4. **Disk runs at 100%**, all processes stay **Blocked waiting on Major Page Faults**, and **CPU usage drops toward 0%**!

```text
CPU Utilization
  ^
  |        /----\
  |       /      \   <-- THRASHING ZONE!
  |      /        \      (Too many processes -> constant swapping -> CPU stalls!)
  |     /          \
  |    /            \
  +--------------------------> Number of Active Processes (Degree of Multiprogramming)
```

### The Working Set Model (by Peter Denning)
- **Working Set ($W$):** The set of distinct pages a process actively uses over a recent time window ($\Delta$).
- **Rule to avoid Thrashing:**
  $$\sum_{i} W_i \le \text{Total Available Physical RAM Frames}$$
- If total active working sets exceed RAM, **no replacement algorithm (not even Optimal!) can stop thrashing** without reducing the load!

### How to Fix Thrashing
1. **Reduce active processes:** Pause/swap out an entire process completely (so remaining processes fit comfortably in RAM), or let Linux **OOM Killer** terminate a memory hog.
2. **Add more physical RAM** (or faster NVMe SSD swap as temporary cushion).
3. **Shrink application memory footprint:** Cap worker count, reduce buffer/cache sizes, fix memory leaks.

---

## 6. Most Asked Interview Questions & Answers

### Q1. Is a Page Fault an error or crash?
**Interview Answer:**
No! A normal Page Fault is a **routine, expected OS event** caused by demand paging (accessing valid virtual memory whose page hasn't been mapped or loaded into RAM yet). By contrast, accessing an *invalid* address (like `NULL`) or violating permissions (writing to read-only memory) causes a **Segmentation Fault (`SIGSEGV`)**, which crashes the process.

### Q2. What is the difference between a Minor Page Fault and a Major Page Fault?
**Interview Answer:**
- A **Minor Page Fault** does **not** require disk I/O—the page is already in RAM (e.g., in the OS page cache or shared across processes) or is a brand-new anonymous zero page; the OS just updates the process's Page Table entry.
- A **Major Page Fault** requires reading the page from **disk or swap**, making it orders of magnitude slower and a major cause of latency spikes.

### Q3. Why doesn't Linux allocate physical RAM immediately when you call `malloc(100 MB)`?
**Interview Answer:**
Because of **lazy allocation (Demand Paging)**! `malloc()` usually only reserves *virtual* address ranges (`Present = 0`). Physical RAM frames are assigned one 4 KB page at a time via fast Minor Page Faults only when your program actually writes to those addresses—saving massive RAM if you allocated more than you use.

### Q4. What is Thrashing, and why can't a better Page Replacement algorithm like LRU cure it?
**Interview Answer:**
Thrashing occurs when the combined working sets of active processes exceed available physical RAM, causing continuous Major Page Faults and disk swapping while CPU utilization collapses. Even an optimal page replacement algorithm cannot fix it because **there simply aren't enough physical frames** to hold all currently active pages—the only real fix is reducing active memory demand or adding RAM.

### Q5. Why does a system feel completely frozen during Thrashing even if CPU usage is low?
**Interview Answer:**
Because threads spend almost all their wall-clock time **Blocked waiting on slow disk I/O** from Major Page Faults, rather than executing instructions on the CPU. Even moving the mouse or switching tabs triggers page faults that wait behind a saturated disk queue!
