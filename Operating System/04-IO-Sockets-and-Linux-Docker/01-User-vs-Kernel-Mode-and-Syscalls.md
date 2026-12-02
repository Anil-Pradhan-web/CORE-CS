# User Mode vs Kernel Mode & System Calls

## 1. 30-Second Interview Answers

- **User vs Kernel Mode:** *"Modern CPUs run code in two primary privilege levels: **User Mode (Ring 3)** for normal apps with restricted hardware access, and **Kernel Mode (Ring 0)** for the OS kernel with unrestricted access to CPU, RAM, and hardware devices. This hardware boundary prevents a buggy or malicious app from crashing the entire OS or reading another app's memory."*
- **System Call:** *"A System Call (`syscall`) is the safe, controlled gateway that allows a User Mode program to ask the OS Kernel to perform a privileged operation—like reading a file, opening a network socket, allocating memory, or spawning a process."*

---

## 2. Why Two Modes Exist (CPU Protection Rings)

Imagine if any normal Python or C script could directly talk to the SSD controller, overwrite page tables, or disable CPU interrupts—one bug in an app would wipe your disk or freeze the whole computer!

Hardware CPUs enforce privilege levels using a **Mode Bit** (x86 uses Protection Rings `0` to `3`, where Linux/Windows primarily use **Ring 0** and **Ring 3**):

```text
+-------------------------------------------------------------------+
|  USER MODE (Ring 3) — Restricted Privilege                        |
|  - Your Python, Java, C++, Browser apps run here                  |
|  - Can only access its own Virtual Memory                         |
|  - CANNOT talk directly to disk, NIC, or other processes' RAM     |
+-------------------------------------------------------------------+
         |                                           ^
         |  syscall / trap (mode bit: 1 -> 0)        | sysret (0 -> 1)
         v                                           |
+-------------------------------------------------------------------+
|  KERNEL MODE (Ring 0) — Full Hardware Privilege                   |
|  - OS Kernel & Device Drivers run here                            |
|  - Full access to physical RAM, Page Tables, CPU, Disk, Network   |
|  - Validates permissions before performing the app's request!     |
+-------------------------------------------------------------------+
```

---

## 3. How a System Call Works (Step by Step)

Suppose your app calls `read(fd, buf, 4096)` to read from a file or socket:

1. **Wrapper Call:** Your app calls the C standard library (`libc`) wrapper `read()`.
2. **Load Registers:** `libc` places the syscall number (e.g., `0` for `read` on Linux x86-64) and arguments (`fd`, `buf`, `4096`) into CPU registers.
3. **Trap to Kernel (`syscall`):** CPU executes the special `syscall` instruction → switches privilege from **User Mode → Kernel Mode** and jumps to the kernel's syscall handler table.
4. **Kernel Validation & Work:** The kernel checks: *"Does this process own `fd`? Is `buf` a valid writable user pointer?"* If valid, it fetches data (from Page Cache or disk/NIC) into `buf`.
5. **Return to User Mode (`sysret`):** Kernel writes the byte count (or `-1` error) into the return register and switches back to **User Mode**.

---

## 4. Why System Calls Are Expensive (and How Real Systems Optimize Them)

A syscall is **much slower than a normal function call** (tens/hundreds of nanoseconds vs ~1 ns) because:
- CPU saves/restores user registers and switches stacks.
- Kernel performs security & pointer checks.
- CPU caches / branch predictors / TLB (with security mitigations like KPTI) take a small hit.

### 3 Real-World Ways Systems Avoid Excess Syscalls
1. **User-Space Buffering (`BufferedWriter` / `stdio`):**
   Calling `write(fd, &ch, 1)` 10,000 times makes **10,000 syscalls** (terribly slow!). Standard libraries buffer small writes in an 8 KB user-space array and make **1 syscall** when full.
2. **Batching / Vector I/O (`readv` / `writev` / `sendmmsg`):**
   Send multiple buffers or packets in a single syscall.
3. **`vDSO` (Virtual Dynamic Shared Object on Linux):**
   Ultra-frequent read-only calls like `gettimeofday()` or `clock_gettime()` are mapped directly into read-only user memory by the kernel—letting apps read the current clock in **0 syscalls**!

---

## 5. Mode Switch vs Context Switch (Quick Clarity)

| Aspect | Mode Switch (e.g., Syscall) | Context Switch |
| :--- | :--- | :--- |
| **What switches?** | Privilege level (`Ring 3 ↔ Ring 0`) inside the **same** process/thread | Running CPU execution from **Process/Thread A → Process/Thread B** |
| **Page Table / Memory changes?** | No (still same process) | Yes (if switching to a different process) |
| **Cost** | Low (nanoseconds) | High (microseconds + CPU cache/TLB misses) |

---

## 6. Most Asked Interview Questions & Answers

### Q1. Why can't user applications access hardware like disks or network cards directly?
**Interview Answer:**
For **security, stability, and fairness**. If user code could directly command disk controllers or overwrite memory mappings, one buggy app could corrupt everyone's files, read passwords from another process's RAM, or hog the CPU forever. Running apps in User Mode forces them to go through Kernel Mode syscalls, where the OS enforces permissions and fair sharing.

### Q2. What happens if a User Mode program tries to execute a privileged instruction (like changing the Page Table register `CR3` or disabling interrupts)?
**Interview Answer:**
The CPU hardware immediately blocks the instruction and raises a **General Protection Fault / Trap** to the kernel, and the OS terminates the offending process (typically with `SIGSEGV` or `SIGILL`).

### Q3. Why is writing 1 MB one byte at a time via raw `write()` syscalls slow, and how do languages fix it?
**Interview Answer:**
Doing 1,048,576 separate `write()` syscalls triggers over a million expensive User↔Kernel mode switches. Languages like C (`fwrite`), Python (`open()` buffering), and Go (`bufio.Writer`) use **user-space buffering**—accumulating bytes in RAM (e.g., 4 KB–64 KB) and calling the kernel `write()` syscall only once per buffer flush.

### Q4. Does a System Call always cause a Context Switch?
**Interview Answer:**
No! A quick syscall like `getpid()` or reading data already sitting in the Kernel Page Cache only causes a **Mode Switch** (User → Kernel → User) and returns directly to the **same thread**. A **Context Switch** only happens if the syscall *blocks* (like waiting on network/disk I/O) or the thread's CPU time slice expires.

### Q5. What is `vDSO` in Linux?
**Interview Answer:**
`vDSO` (Virtual Dynamic Shared Object) is a small kernel-provided shared library automatically mapped into every user process's virtual memory. It lets super-common read-only calls like `clock_gettime()` run purely in **User Mode** without paying the cost of a kernel trap/syscall.
