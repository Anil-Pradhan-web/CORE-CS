# Process vs Thread (and Concurrency Basics)

## 1. Quick Foundation: Concurrency vs Parallelism

Before comparing processes and threads, make sure you are crystal clear on these two terms—interviewers often test this in the first 2 minutes.

| Concept | Simple Meaning | Hardware Needed | Real-World Analogy |
| :--- | :--- | :--- | :--- |
| **Concurrency** | Dealing with multiple tasks at the same time (tasks take turns making progress via time-slicing). | Works even on **1 CPU core** | **1 chef** chopping onions, then stirring soup, then checking the oven. |
| **Parallelism** | Executing multiple tasks at the **exact same instant**. | Requires **multiple CPU cores** | **2 chefs** in the kitchen: one chops onions while the other stirs soup simultaneously. |

> **Key takeaway:** Concurrency is about *structure* (handling multiple things); parallelism is about *execution* (doing multiple things at once).

---

## 2. What is a Process?

### 30-Second Interview Answer
> *"A process is a program in execution. When you run a program, the OS loads it into memory and gives it its own isolated virtual address space, a Process ID (PID), system resources like open files, and at least one main thread of execution."*

### Simple Explanation
- A **program** is passive (just code sitting on disk, like `chrome.exe` or `app.py`).
- A **process** is active (a running instance of that program in RAM).
- If you open two terminal windows, that is **one program** running as **two separate processes**, each with its own memory and PID.
- Processes are **isolated** by default: Process A cannot read or crash Process B's memory.

### Process Memory Layout
Every process gets its own virtual memory divided into clear sections:

```text
High Address
+---------------------------+
|           Stack           |  <- Local variables, function calls, return addresses
|             |             |     (grows downward)
|             v             |
|                           |
|        (Free Space)       |
|             ^             |
|             |             |
|           Heap            |  <- Dynamically allocated memory (malloc, new, objects)
+---------------------------+     (grows upward)
|   Uninitialized Data (BSS)|  <- Uninitialized global/static variables
+---------------------------+
|     Initialized Data      |  <- Initialized global/static variables
+---------------------------+
|       Text / Code         |  <- Compiled machine instructions (read-only)
+---------------------------+
Low Address
```

### Process Lifecycle States
An OS moves a process through these states during its lifetime:

```text
          admitted                 scheduled / dispatched
[ New ] -----------> [ Ready ] ----------------------------> [ Running ]
                        ^                                      /    |
                        |         preempted (time slice)      /     |
                        +------------------------------------+      |
                        |                                           | I/O or event wait
                        |    I/O or event completed                 v
                        +------------------------------------ [ Waiting / Blocked ]
                                                                    |
                                      (exit from Running) ---------> [ Terminated ]
```

- **New**: Process is being created.
- **Ready**: Loaded in memory, waiting in queue for a CPU core.
- **Running**: Instructions are currently executing on a CPU core.
- **Waiting / Blocked**: Paused waiting for an event (disk read, network packet, user input, lock).
- **Terminated**: Finished execution; OS cleans up resources (after parent reads its exit status).

---

## 3. What is a Thread?

### 30-Second Interview Answer
> *"A thread is the smallest unit of CPU execution inside a process—often called a lightweight process. All threads in the same process share code, heap memory, and open files, while each thread keeps its own stack, registers, and program counter."*

### Simple Explanation
- Think of a **process** as a **house**, and **threads** as **people living inside that house**.
- The people share the kitchen, living room, and Wi-Fi (**Heap, Global Data, Code, Open Files**).
- Each person has their own personal backpack and notebook (**Stack, Registers, Program Counter**) so they don't mix up what they are personally working on.

### What Threads Share vs Keep Separate

```text
+-------------------------------------------------------------------+
|                             PROCESS                               |
|                                                                   |
|  SHARED BY ALL THREADS:                                           |
|  [ Code (Text) ]  [ Global Data ]  [ Heap ]  [ Open Files / PID ] |
|                                                                   |
|  +-----------------------+       +-----------------------+        |
|  |       Thread 1        |       |       Thread 2        |        |
|  |  - Thread ID (TID)    |       |  - Thread ID (TID)    |        |
|  |  - Program Counter    |       |  - Program Counter    |        |
|  |  - CPU Registers      |       |  - CPU Registers      |        |
|  |  - Private Stack      |       |  - Private Stack      |        |
|  +-----------------------+       +-----------------------+        |
+-------------------------------------------------------------------+
```

- **Why does each thread need its own Stack?**
  Because Thread 1 might be inside `login()` calling `hash_password()`, while Thread 2 is inside `fetch_orders()`. If they shared one stack, their function call frames and local variables would overwrite each other.
- **Why does each thread need its own Program Counter (PC) and Registers?**
  Because the OS can pause Thread 1 at line 42 and switch to Thread 2 at line 99. Saving each thread's PC and registers lets each resume from its exact instruction.

---

## 4. User-Level Threads vs Kernel-Level Threads

| Feature | User-Level Threads (ULT) | Kernel-Level Threads (KLT) |
| :--- | :--- | :--- |
| **Managed by** | User-space runtime/library (OS doesn't see individual threads) | Operating System Kernel |
| **Creation & Switching** | Very fast (no kernel mode switch) | Slower (requires system call / kernel involvement) |
| **Multi-core Parallelism** | Not possible in pure M:1 model (OS sees 1 process) | Yes — OS schedules different threads on different cores |
| **Blocking System Call** | In M:1, if one thread blocks on I/O, the whole process blocks | Only the blocking thread waits; other threads keep running |
| **Real-World Examples** | Old green threads; M:N runtimes like Go goroutines (mapped onto OS threads) | Linux `pthreads` (`1:1`), Windows threads |

---

## 5. Process vs Thread: Master Comparison Table

| Dimension | Process | Thread |
| :--- | :--- | :--- |
| **Definition** | Independent program in execution | Execution unit inside a process |
| **Memory Space** | Separate virtual address space (isolated) | Shares address space (code, data, heap) with sibling threads |
| **Private Data** | Everything is private | Stack, Registers, Program Counter, TID |
| **Creation Speed** | Slow (allocates address space, page tables, PCB) | Fast (allocates only stack + TCB) |
| **Context Switch Cost** | High (involves page table / TLB impact) | Low (same memory space, no page table switch) |
| **Communication (IPC)** | Needs explicit IPC (Pipes, Shared Memory, Sockets) | Direct via shared heap/global variables (needs locks!) |
| **Fault Isolation** | High — one process crash doesn't crash others | Low — one unhandled segfault crashes the entire process |
| **Synchronization** | Rarely needed unless using shared memory | Mandatory (Mutex, Semaphore) to prevent race conditions |

---

## 6. Most Asked Interview Questions & Answers

### Q1. What is the main difference between a process and a thread?
**Interview Answer:**
A process is an independent running program with its own isolated memory space and resources, whereas a thread is a lightweight execution path *inside* a process. Threads in the same process share heap memory, code, and open files, which makes communication fast and context switching cheap—but also means we must use locks to avoid race conditions, and one crashing thread can bring down the whole process.

### Q2. What resources do threads share, and what is private to each thread?
**Interview Answer:**
- **Shared:** Code segment, Global/static data, Heap memory, Open file descriptors, Process ID (PID).
- **Private:** Stack (local variables and function call frames), Program Counter (next instruction), CPU Registers, Thread ID (TID), and Thread state.

### Q3. Can two threads in the same process access each other's local variables?
**Interview Answer:**
By default, local variables live on each thread's private stack, so other threads don't automatically see them. However, because all threads share the *same virtual address space*, if Thread A takes a pointer/reference to its stack variable and passes it to Thread B, Thread B *can* read or modify it—though doing so is dangerous if Thread A's function returns and pops that stack frame!

### Q4. Why is creating a thread much faster than creating a process?
**Interview Answer:**
Creating a process requires the OS to set up a new virtual address space, duplicate page tables (even with Copy-on-Write in `fork()`), copy file descriptor tables, and initialize a full PCB. Creating a thread only requires allocating a small stack and a Thread Control Block (TCB) inside the *existing* address space.

### Q5. If a thread crashes (e.g., division by zero or segmentation fault), what happens to other threads?
**Interview Answer:**
Because all threads share the same process address space and fault signals target the process, an unhandled crash like a segmentation fault terminates the **entire process**, killing all sibling threads with it. That's why browsers like Chrome use separate **processes** for different tabs instead of just threads—so one bad tab doesn't crash the whole browser.

### Q6. What are Zombie and Orphan processes?
**Interview Answer:**
- **Zombie Process:** A process that has finished executing (`Terminated`), yet still has an entry in the OS process table because its parent hasn't read its exit status using `wait()`. It uses almost no RAM/CPU, only a PID slot.
- **Orphan Process:** A running process whose parent exited before it finished. The OS automatically re-parents the orphan to the init/root process (`PID 1` on Linux, e.g., `systemd`), which will clean it up when it finishes.

### Q7. When should you use multiple processes instead of multiple threads?
**Interview Answer:**
Use **multiple processes** when you need strong fault isolation (e.g., browser tabs, worker sandboxes), security boundaries, or want to bypass runtime locks like Python's GIL for CPU-bound work. Use **multiple threads** when tasks need to share large in-memory state frequently with low switching overhead (e.g., concurrent request handlers in Java/C++/Go).
