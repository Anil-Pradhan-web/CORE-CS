# Process Control Block (PCB) & Context Switching

## 1. 30-Second Interview Answers

- **PCB:** *"A Process Control Block is the kernel data structure the OS creates for every process. It stores everything the OS needs to pause, track, schedule, and resume that process—like its PID, state, CPU registers, program counter, memory page table pointer, and open files."*
- **Context Switching:** *"Context switching is the OS mechanism of saving the current CPU state of a running process or thread into its PCB/TCB and loading the saved state of another process or thread so multiple tasks can share CPU cores."*

---

## 2. Process Control Block (PCB)

Think of a PCB as a **video game save file** for a running program. Whenever the OS pauses a process to let another run, it saves the exact checkpoint in the PCB so the process can continue later without losing a single register value.

- In Linux, the PCB is implemented as `struct task_struct`.
- **Where is the PCB stored?** Always in **protected Kernel Memory**, never in user memory—otherwise a buggy or malicious program could overwrite its own priority or memory limits.

### Key Information Stored Inside a PCB

```text
+----------------------------------------------------+
|              PROCESS CONTROL BLOCK (PCB)           |
+----------------------------------------------------+
| 1. Process ID (PID) & Parent PID (PPID)            |
| 2. Process State (New, Ready, Running, Blocked...) |
| 3. Program Counter (PC)  -> Next instruction addr  |
| 4. CPU Registers         -> General regs, SP, flags|
| 5. CPU Scheduling Info   -> Priority, queue ptrs   |
| 6. Memory Mgmt Info      -> Page table base (CR3)  |
| 7. I/O & Files Info      -> Open FD table, devices |
| 8. Accounting & Security -> CPU time, UID, GID     |
+----------------------------------------------------+
```

### What About Thread Control Block (TCB)?
Threads are lighter, so each thread gets a **TCB** containing only thread-specific state:
- Thread ID (TID)
- Thread State (Ready, Running, Blocked)
- Program Counter (PC)
- CPU Registers & Stack Pointer (SP)
- Scheduling priority
- **Pointer back to the parent PCB** (so it knows which memory space and open files it belongs to)

---

## 3. How Context Switching Works (Step by Step)

Suppose **Process P1** is running on CPU Core 0, and its time slice expires (timer interrupt). The OS wants to run **Process P2**.

```text
Process P1                  Operating System (Kernel)                Process P2
    |                                   |                                |
    |--- Executing instructions         |                                |
    |                                   |                                |
    |--- Timer Interrupt / Syscall ---->| (Switch to Kernel Mode)        |
    |                                   | 1. Save P1 registers & PC      |
    |                                   |    into PCB_1                  |
    |                                   | 2. Move PCB_1 to Ready Queue   |
    |                                   | 3. Scheduler picks P2          |
    |                                   | 4. Switch Page Table (P1->P2)  |
    |                                   | 5. Load P2 registers & PC      |
    |                                   |    from PCB_2                  |
    |                                   | (Return to User Mode) -------->|
    |                                   |                                |--- Resumes execution
    |                                   |                                |
   (Idle/Waiting)                       |                                |
```

### Exact Steps
1. **Trigger occurs:** Timer interrupt (preemption), I/O request (`read()` blocks), or a higher-priority task becomes ready.
2. **Switch to Kernel Mode:** CPU traps into privileged kernel mode.
3. **Save Current Context:** OS saves P1's registers, Stack Pointer, and Program Counter into **PCB₁**.
4. **Update State & Queues:** OS changes P1's state (`Running` → `Ready` or `Blocked`) and places PCB₁ into the appropriate queue.
5. **Schedule Next Task:** OS scheduler chooses the next runnable process (**P2**) from the Ready Queue.
6. **Switch Memory Context (for different processes):** OS loads P2's Page Table base register (e.g., `CR3` register on x86). This changes the active virtual-to-physical memory mapping and often invalidates/flushes cached address translations in the **TLB (Translation Lookaside Buffer)**.
7. **Restore Next Context:** OS loads P2's registers, Stack Pointer, and Program Counter from **PCB₂**.
8. **Resume Execution:** CPU returns to User Mode and jumps to P2's restored Program Counter.

---

## 4. Why is Context Switching Expensive?

Context switching does **zero useful user work**—it is pure OS overhead. Its cost comes in two parts:

1. **Direct Cost (Small, microseconds):**
   - Saving and restoring CPU registers.
   - Running the kernel scheduler algorithm.
   - Switching kernel stacks.
2. **Indirect Cost (Often MUCH bigger!):**
   - **CPU Cache Pollution (Cold Cache):** P1's hot data sitting in L1/L2/L3 CPU caches gets overwritten by P2. When P1 resumes later, it suffers lots of slow RAM cache misses.
   - **TLB Flush / Misses:** Switching between *processes* changes the page table, causing TLB (address translation cache) misses until P2 warms it up again (unless hardware ASID/PCID tags reduce flushes).
   - **CPU Pipeline Flush:** In-flight CPU instructions have to be discarded on mode/context transitions.

---

## 5. Process Switch vs Thread Switch vs Mode Switch

Interviewers love asking you to distinguish these three!

| Switch Type | What Changes? | Page Table / TLB Impact? | Cost | Example |
| :--- | :--- | :--- | :--- | :--- |
| **Mode Switch** | User Mode ↔ Kernel Mode within the **same thread** | No (same process) | Lowest | Calling `read()` or `gettimeofday()` syscall |
| **Thread Context Switch** | Thread A → Thread B inside the **same process** | No (same virtual address space) | Medium | Switching between two worker threads |
| **Process Context Switch** | Process P1 → Process P2 (**different processes**) | Yes (page tables switch; TLB misses) | Highest | Switching from Chrome to VS Code |

> **Key rule:** Every context switch involves a mode switch into the kernel, *but* a mode switch (like a quick system call) does **not** necessarily cause a context switch.

---

## 6. Triggers for Context Switching

1. **Multitasking / Time Quantum Expiry:** OS scheduler preempts a process after its fair time slice (e.g., a few milliseconds) ends.
2. **Blocking / I/O Wait:** Running thread requests disk/network I/O or waits on a mutex/lock, so the OS switches to another ready task instead of wasting CPU cycles.
3. **Higher-Priority Preemption / Interrupts:** A real-time or higher-priority task wakes up and preempts the current task.

---

## 7. Most Asked Interview Questions & Answers

### Q1. What is a PCB and what happens if the OS loses it?
**Interview Answer:**
The PCB (Process Control Block) is the kernel data structure holding a process's identity, state, saved CPU registers, program counter, memory page table pointer, and open files. Without its PCB, the OS wouldn't know where the process stopped executing, which memory belongs to it, or how to schedule or clean it up.

### Q2. Why is a thread context switch faster than a process context switch?
**Interview Answer:**
Because threads inside the same process **share the same virtual address space (same page table)**. Switching threads only requires saving and restoring CPU registers, the stack pointer, and the program counter. Switching between *different processes* also switches the page table, which invalidates TLB entries and causes heavier CPU cache/TLB misses.

### Q3. Differentiate between a Mode Switch and a Context Switch.
**Interview Answer:**
A **mode switch** changes the CPU privilege level from User Mode to Kernel Mode (or back) while staying inside the *same* process—for example, during a system call. A **context switch** stops running one process or thread entirely and switches the CPU to a *different* process or thread, saving and restoring full execution context and running the scheduler.

### Q4. If a CPU has 4 cores, how can spawning 500 CPU-heavy threads make the app *slower* than 4 threads?
**Interview Answer:**
Only 4 threads can actually run at the same instant on 4 cores. With 500 runnable CPU-bound threads, the OS constantly performs context switches to give everyone a turn. You pay high direct switching overhead plus massive **indirect cache/TLB miss penalties**—spending CPU time switching instead of computing (known as thrashing/over-subscription).

### Q5. What is a TLB and why does it matter during a process context switch?
**Interview Answer:**
The TLB (Translation Lookaside Buffer) is a tiny, ultra-fast hardware cache inside the MMU that stores recent virtual-to-physical memory address translations. When switching to a different process, virtual addresses map to completely different physical RAM, so old TLB entries become invalid (flushed or tagged by ASID), causing slower page-table lookups until the new process warms up the TLB.

### Q6. When does a context switch happen voluntarily vs involuntarily?
**Interview Answer:**
- **Voluntary (Cooperative):** The task itself blocks—for example, calling `sleep()`, waiting on disk/network I/O, or waiting to acquire a lock.
- **Involuntary (Preemptive):** The OS forces the task off the CPU—for example, its time slice expired or a higher-priority task became ready.
