# Inter-Process Communication (IPC): Pipes, Shared Memory & Sockets

## 1. 30-Second Interview Answer
> *"Because processes have isolated memory spaces, one process cannot directly read another process's variables. Inter-Process Communication (IPC) is the set of OS mechanisms—like Pipes, Shared Memory, and Sockets—that let separate processes exchange data and coordinate safely."*

---

## 2. Two Core Models of IPC

Every IPC mechanism falls into one of two models:

```text
Model A: Message Passing (Pipes, Sockets, Message Queues)
+-----------+        write()         +---------------+        read()         +-----------+
| Process A | ---------------------> | Kernel Buffer | --------------------> | Process B |
+-----------+   (copy user -> kernel)+---------------+   (copy kernel -> user)+-----------+

Model B: Shared Memory (shmget / mmap)
+-----------+                                                                +-----------+
| Process A | --------+                                            +-------- | Process B |
+-----------+         |         +-----------------------+          |         +-----------+
                      +-------> |  Shared Physical RAM  | <--------+
                                +-----------------------+
                       (No kernel copy during read/write — fastest!)
```

1. **Message Passing:** OS kernel acts as the middleman. Data is copied from Process A → Kernel → Process B. Safer and handles synchronization automatically, but has data-copy + syscall overhead.
2. **Shared Memory:** OS maps the **same physical RAM pages** into both processes' virtual address spaces. After setup, processes read/write directly in memory with **zero kernel copies**—fastest IPC, but **you must handle synchronization manually** (using mutexes/semaphores).

---

## 3. Deep Dive: Pipes

A **Pipe** is a one-way (unidirectional / half-duplex) byte stream managed inside kernel memory. Think of a water pipe: water flows in from one end and comes out the other in **FIFO (First-In, First-Out)** order.

### A. Anonymous (Unnamed) Pipes
- Created using `pipe(fd)` where `fd[0]` is the **read end** and `fd[1]` is the **write end**.
- Works **only between related processes** (e.g., parent and child created via `fork()`, because child inherits the open file descriptors).
- Exists only in RAM while the processes are alive; disappears once closed.
- **Classic real-world example:** Shell pipelines like `cat access.log | grep "500" | wc -l`.

```text
Parent Process (write: fd[1]) -----> [ Kernel Pipe Buffer ] -----> Child Process (read: fd[0])
```

### B. Named Pipes (FIFOs)
- Created via `mkfifo("/tmp/my_pipe")`—it creates a special file path on the filesystem.
- Works between **unrelated processes** on the same machine because any process with permission can open it by path.
- **Important Interview Fact:** Even though it has a filename on disk, the data itself **does NOT get written to disk**—it flows through a kernel RAM buffer!

### Pipe Behavior Edge Cases (Interview Favorites!)
- **Reading an empty pipe:** Blocks until data arrives (or returns `0` / EOF once *all* write ends are closed).
- **Writing to a full pipe:** Blocks until the reader drains space from the buffer.
- **Writing when all read ends are closed:** Kernel sends `SIGPIPE` to the writer (or returns `EPIPE` error).

---

## 4. Deep Dive: Shared Memory

Shared memory lets two or more processes directly share a segment of physical RAM.

### How It Works
1. Process A asks the OS to create/open a shared memory segment (e.g., POSIX `shm_open()` + `mmap()`, or System V `shmget()` + `shmat()`).
2. Process B opens the same shared memory name/key and maps it into its own virtual address space.
3. Now both processes have pointers pointing to the **exact same physical RAM pages** (even if the virtual addresses differ in A and B!).

### Why It Is Fastest (and Its Biggest Trap)
- **Fastest IPC:** Once mapped, reading and writing are normal memory instructions—no system calls and no kernel copying per message!
- **Biggest Trap:** The OS provides **zero synchronization**. If Process A writes half a struct while Process B reads it simultaneously, you get **data corruption (race conditions)**. You *must* combine Shared Memory with a **process-shared Mutex, Semaphore, or Atomic flags**.

### Real-World Use Cases
- High-frequency video/audio frame sharing (browser GPU compositor ↔ renderer processes).
- Database buffer pools (e.g., PostgreSQL shared buffers across worker processes).
- Real-time trading/telemetry engines on the same host.

---

## 5. Deep Dive: Sockets

A **Socket** is a **two-way (full-duplex)** communication endpoint. Unlike pipes, sockets work both on the same machine and across the network!

### A. UNIX Domain Sockets (`AF_UNIX`)
- Used for **same-machine** IPC using a file path (e.g., `/var/run/docker.sock`, `/tmp/mysql.sock`).
- **Why faster than TCP `localhost`?** It skips the entire network stack (no IP routing, no TCP checksums, no packet headers/ACK overhead)—the kernel passes data directly between socket buffers.
- Supports file-descriptor passing between unrelated processes (a neat UNIX superpower!).

### B. Network Sockets (`AF_INET` / `AF_INET6`)
- Used across **different machines** (or same machine via `127.0.0.1`) using **IP + Port**.
- **TCP Socket (`SOCK_STREAM`):** Reliable, ordered, connection-oriented byte stream (HTTP, DB connections).
- **UDP Socket (`SOCK_DGRAM`):** Unreliable, connectionless datagrams, ultra-low overhead (DNS, video streaming, gaming).

### Real-World Use Cases
- Docker CLI talking to Docker Daemon (`/var/run/docker.sock` — UNIX socket).
- Nginx reverse-proxying to Gunicorn/Node backend (UNIX socket or TCP socket).
- Microservices talking across servers (TCP/gRPC/HTTP).

---

## 6. Quick Mention: Other IPC Mechanisms
- **Message Queues** (POSIX `mq_open`, System V `msgget`): Kernel-managed queue with **message boundaries** and **priorities** (unlike pipes, which are raw byte streams).
- **Signals** (`SIGINT`, `SIGTERM`, `SIGKILL`): Asynchronous lightweight notifications (no data payload, just a signal number) to alert/control a process.

---

## 7. Comparison Table: Pipes vs Shared Memory vs Sockets

| Feature | Anonymous Pipe | Named Pipe (FIFO) | Shared Memory | UNIX Domain Socket | Network Socket (TCP) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Direction** | Unidirectional (1-way) | Unidirectional (usually) | Bidirectional | Full-duplex (2-way) | Full-duplex (2-way) |
| **Who can use it?** | Related processes only (`fork`) | Unrelated processes (same host) | Unrelated processes (same host) | Unrelated processes (same host) | Same host OR across network |
| **Speed** | Fast (kernel copy) | Fast (kernel copy) | **Fastest** (zero-copy RAM) | Very fast (skips TCP/IP stack) | Slower (full TCP/IP stack) |
| **Synchronization** | Built-in by OS | Built-in by OS | **Manual** (Mutex/Semaphore needed!) | Built-in by OS | Built-in by OS |
| **Data Format** | Raw byte stream | Raw byte stream | Raw memory bytes / structs | Byte stream or datagrams | Byte stream (TCP) / packets (UDP) |
| **Common Example** | `ls \| grep txt` | Local daemon pipe | Video frames / Postgres buffers | Docker / Nginx ↔ App | Browser ↔ Server API |

---

## 8. Most Asked Interview Questions & Answers

### Q1. Why do we need IPC if threads can share memory directly?
**Interview Answer:**
Threads share memory inside one process, but separate **processes** are strictly isolated by the OS virtual memory system for security and fault isolation. When independent applications or sandboxed workers (like Chrome tabs, shell commands, or microservices) need to exchange data, they must go through OS-provided IPC channels.

### Q2. Which IPC mechanism is the fastest, and what is the catch?
**Interview Answer:**
**Shared Memory** is the fastest IPC because after the OS maps the shared physical RAM pages into each process's address space, processes exchange data directly via memory reads/writes with **zero kernel copies or per-message system calls**. The catch is that it provides **no built-in synchronization**—developers must manually guard reads and writes with Mutexes or Semaphores to avoid race conditions.

### Q3. What is the difference between an Anonymous Pipe and a Named Pipe (FIFO)?
**Interview Answer:**
An anonymous pipe has no name on the filesystem and can only connect **related processes** (like parent and child after `fork()`). A named pipe (`mkfifo`) has a filesystem path so **unrelated processes** on the same machine can open and communicate through it—though its actual data still travels through a kernel memory buffer, not disk.

### Q4. Why are UNIX Domain Sockets faster than TCP `localhost` sockets?
**Interview Answer:**
Even on `127.0.0.1`, TCP sockets push data through the full TCP/IP networking stack (routing lookups, TCP headers, sequence numbers, checksums, ACKs). UNIX Domain Sockets (`AF_UNIX`) know both endpoints are on the same kernel, so they bypass the network stack completely and transfer bytes directly inside kernel socket buffers.

### Q5. When would you choose Sockets over Shared Memory or Pipes?
**Interview Answer:**
- Choose **Sockets** when you need two-way communication, multiple clients talking to one server, or communication across different machines (or Docker containers).
- Choose **Shared Memory** only when same-machine latency/throughput is critical (e.g., huge buffers, high-frequency IPC) and you're willing to manage locking.
- Choose **Pipes** for simple, one-way streaming between producer and consumer on the same host.

### Q6. What happens if a process reads from an empty pipe or writes to a pipe whose reader exited?
**Interview Answer:**
- **Reading empty pipe:** The reader blocks until data arrives. If *all* write ends are closed, `read()` returns `0` (EOF).
- **Writing when no readers exist:** The kernel sends `SIGPIPE` to the writing process (which kills it by default unless handled) or returns `EPIPE` ("Broken pipe").

### Q7. Message Passing vs Shared Memory — how do you explain the trade-off in an interview?
**Interview Answer:**
Message passing (Pipes, Sockets) is easier and safer because the OS handles buffering and synchronization, making it ideal for small/medium payloads or distributed systems—at the cost of extra kernel data copies. Shared Memory eliminates copying for maximum speed on a single machine, at the cost of manual synchronization complexity.
