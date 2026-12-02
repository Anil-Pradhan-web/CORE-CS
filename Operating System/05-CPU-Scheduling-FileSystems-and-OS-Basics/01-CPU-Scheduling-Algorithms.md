# CPU Scheduling Algorithms

## 1. 30-Second Interview Answer
> *"CPU Scheduling decides which Ready process or thread gets the CPU core next. Simple policies like FCFS suffer from the Convoy Effect, while SJF/SRTF minimize average waiting time at the risk of starving long jobs. Interactive OSes rely on preemptive fair scheduling like Round Robin, MLFQ, and Linux's CFS (which picks the task with the smallest `vruntime` from a Red-Black Tree)."*

---

## 2. Preemptive vs Non-Preemptive Scheduling

| Type | How It Works | Pros | Cons | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Non-Preemptive** | Process keeps CPU until it exits or voluntarily blocks on I/O | Low context-switch overhead, simple | One long CPU job stalls interactive tasks | FCFS, Non-preemptive SJF |
| **Preemptive** | OS can interrupt a running process (e.g., timer expires or higher-priority job arrives) | Responsive UI/APIs, prevents CPU monopolization | Needs synchronization for shared kernel/user state; more context switches | Round Robin, SRTF, MLFQ, Linux CFS |

---

## 3. Core Scheduling Metrics (Formulas!)

- **Arrival Time (`AT`):** When task enters Ready Queue.
- **Burst Time (`BT`):** Total CPU time the task needs.
- **Completion Time (`CT`):** When task finishes completely.
- **Turnaround Time (`TAT`):** `CT - AT` *(total time spent from arrival to finish)*.
- **Waiting Time (`WT`):** `TAT - BT` *(time spent sitting idle in Ready Queue)*.
- **Response Time (`RT`):** `First Run Time - AT` *(crucial for interactive apps—how fast it first reacts!)*.

---

## 4. Classic Scheduling Algorithms Compared

### 1. FCFS (First-Come, First-Served) — Non-Preemptive
- Runs tasks strictly in arrival order (FIFO queue).
- **Big Flaw — Convoy Effect:** If a 100 ms CPU-heavy job arrives 1 ms before five tiny 2 ms jobs, all five tiny jobs sit stuck behind the slow giant, inflating average waiting time!

### 2. SJF (Shortest Job First) & SRTF (Shortest Remaining Time First)
- **SJF (Non-preemptive)** / **SRTF (Preemptive):** Always runs the task with the smallest CPU burst (or smallest remaining time).
- **Provably Optimal:** Gives the **minimum possible average waiting time**!
- **Two Big Flaws:**
  1. **Starvation:** Long jobs may never run if short jobs keep arriving.
  2. **Impossible to know future burst time:** OS can only estimate next CPU burst using past bursts (exponential moving average).

### 3. Round Robin (RR) — Preemptive
- Gives every ready process a fixed **Time Quantum (`q`)**, typically 10–100 ms, in circular FIFO order.
- **Time Quantum Trade-off (Interview Favorite!):**
  - If `q` is **too large** → degrades into **FCFS** (poor response time!).
  - If `q` is **too small** → CPU wastes too much time doing **context switches**!
  - Rule of thumb: `q` should be larger than ~80% of typical short CPU bursts, and way larger than context-switch time.

### 4. Priority Scheduling & Aging
- Always runs highest-priority task first.
- **Problem:** **Starvation** (low-priority jobs wait forever!).
- **Solution — Aging:** Gradually increase a waiting job's priority the longer it sits in the Ready Queue, guaranteeing it eventually runs.

### 5. MLFQ (Multi-Level Feedback Queue)
- Used conceptually by Windows/macOS/BSD! Uses multiple priority queues:
  - Interactive / I/O-bound tasks yield quickly before their short quantum ends → stay at **high priority** (snappy response!).
  - CPU-heavy hogs burn their full quantum → get demoted to **lower-priority queues** (which have longer time slices to cut context-switch overhead).
  - Periodic **Priority Boost** moves everyone back to the top queue to prevent starvation.

---

## 5. How Modern Linux Schedules Tasks: CFS (and EEVDF)

### Completely Fair Scheduler (CFS)
Instead of fixed rigid time slices, Linux CFS aims to give every runnable task a fair share of CPU time:
1. Every task tracks **`vruntime` (Virtual Runtime)** — how much weighted CPU time it has already consumed.
2. All runnable tasks sit in a **Red-Black Tree (RB-Tree)** sorted by `vruntime`.
3. Scheduler always picks the **leftmost node** (smallest `vruntime`—the task that has gotten the *least* CPU so far!) in **$O(1)$** (cached pointer), while inserting/updating takes **$O(\log N)$**.
4. **Priority (`nice` values `-20` to `+19`):** Higher-priority tasks (`-20`) accumulate `vruntime` *slower* than low-priority tasks (`+19`), so they naturally get more physical CPU time!

> **Modern Linux Update:** Starting in Linux kernel **6.6**, Linux transitioned from CFS to **EEVDF (Earliest Eligible Virtual Deadline First)** to improve latency consistency for short interactive tasks without needing ad-hoc heuristics.

---

## 6. Quick Comparison Table

| Algorithm | Preemptive? | Starvation? | Best For | Biggest Weakness |
| :--- | :--- | :--- | :--- | :--- |
| **FCFS** | No | No | Simple batch queues | **Convoy Effect** (terrible avg wait) |
| **SJF / SRTF** | SJF: No / SRTF: Yes | **Yes** (long jobs) | Minimum avg waiting time | Needs future burst length; starvation |
| **Round Robin** | Yes | No | Fair time-sharing | Choosing time quantum `q` |
| **Priority** | Both variants | **Yes** (needs Aging) | Real-time / critical tasks | Starvation + Priority Inversion |
| **MLFQ / CFS** | Yes | Prevented | General-purpose OSes | More complex implementation |

---

## 7. Most Asked Interview Questions & Answers

### Q1. What is the Convoy Effect in CPU Scheduling?
**Interview Answer:**
In non-preemptive **FCFS**, when one long CPU-bound process grabs the CPU, several short I/O-bound processes queue up behind it and wait for a long time instead of finishing quickly and going back to I/O—drastically hurting both average waiting time and overall I/O device utilization.

### Q2. Why can't general-purpose OSes use pure SJF/SRTF?
**Interview Answer:**
First, the OS cannot predict exactly how many milliseconds a program's next CPU burst will take before running it. Second, pure SJF causes **starvation** for long-running tasks if short tasks keep arriving continuously.

### Q3. How does choosing the Time Quantum affect Round Robin performance?
**Interview Answer:**
If the time quantum is too large, processes finish within one slice and Round Robin behaves just like FCFS with sluggish response time. If it is too small, the OS spends a huge percentage of CPU time on context-switching overhead and cold CPU cache/TLB misses instead of useful work.

### Q4. How does Aging prevent Starvation?
**Interview Answer:**
Aging gradually increases the priority of any ready task based on how long it has been waiting in the Ready Queue. Even the lowest-priority task eventually rises high enough to beat newly arriving tasks and run.

### Q5. How does Linux's Completely Fair Scheduler (CFS) decide which process runs next?
**Interview Answer:**
CFS tracks each runnable task's **`vruntime`** (weighted CPU time used so far) inside a **Red-Black Tree**. It always schedules the task with the **smallest `vruntime`** (the leftmost node, cached for $O(1)$ lookup), ensuring fair CPU sharing weighted by `nice` priority.
