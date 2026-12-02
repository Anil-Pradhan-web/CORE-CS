# Most Asked Interview Questions: I/O, Sockets & Linux/Docker

Use this sheet for **quick 10-minute revision** before Systems, Backend, DevOps, or OS interviews. For deep explanations, check the individual files in this folder:
- [User vs Kernel Mode & Syscalls](./01-User-vs-Kernel-Mode-and-Syscalls.md)
- [Blocking vs Non-Blocking I/O & epoll](./02-Blocking-NonBlocking-IO-and-epoll.md)
- [File Descriptors & ulimit](./03-File-Descriptors-and-ulimit.md)
- [Write-Ahead Logging (WAL) & fsync](./04-WAL-and-fsync.md)
- [Docker (Namespaces + Cgroups) & Signals](./05-Docker-Namespaces-Cgroups-and-Signals.md)

---

## Part 1: Rapid-Fire One-Liners

1. **User Mode vs Kernel Mode?**
   User Mode (Ring 3) restricts apps from direct hardware/memory access; Kernel Mode (Ring 0) has full hardware access. Apps cross via System Calls.
2. **Syscall vs Context Switch?**
   Every context switch enters Kernel Mode, *but* a fast syscall (like `getpid()`) is just a Mode Switch within the *same* thread—no context switch!
3. **Why is `epoll` faster than `select`/`poll`?**
   `select`/`poll` copy and scan all $N$ FDs linearly ($O(N)$) on every call; `epoll` watches FDs in a kernel Red-Black Tree and returns only ready events from a Ready List ($O(1)$ per active FD).
4. **Level-Triggered vs Edge-Triggered `epoll`?**
   Level-Triggered repeats notifications while unread data remains; Edge-Triggered fires once per new arrival (must loop `recv()` until `EAGAIN`).
5. **What is `ulimit -n`?**
   The max open File Descriptors per process (including network sockets!). Hitting it causes `EMFILE: Too many open files`.
6. **Does `write()` + `flush()` save data to physical disk?**
   No—it only reaches the volatile OS Kernel Page Cache in RAM! You need `fsync()` / `fdatasync()` for physical disk durability.
7. **Why do databases use WAL?**
   Appending sequentially to a WAL + `fsync()` before modifying scattered B-Tree files turns slow random writes into fast sequential writes and guarantees ACID crash recovery.
8. **What powers Docker containers under the hood?**
   Shared Host Linux Kernel + **Namespaces** (isolation: `pid`, `net`, `mnt`, `ipc`, `uts`, `user`) + **Cgroups** (resource limits: CPU, RAM, PIDs, I/O).
9. **`SIGTERM` vs `SIGKILL`?**
   `SIGTERM` (`15`) can be caught for graceful cleanup; `SIGKILL` (`9`) kills immediately via kernel and cannot be caught or ignored.
10. **What does `Exit Code 137` mean?**
    `128 + 9` = killed by `SIGKILL` (commonly either container cgroup **OOMKilled** or `docker stop` hitting its 10s timeout!).

---

## Part 2: Tricky Conceptual Questions

### 1. Why doesn't `epoll` make reading a huge local disk file non-blocking?
**Answer:**
In Linux, `epoll` only tracks readiness for pipes, sockets, terminals, and eventfds—regular disk files always report "ready" immediately, so calling `read()` on an uncached disk file still blocks the event-loop thread! That's why Python `asyncio` / Node.js offload disk file I/O to a worker thread pool (or Linux uses **`io_uring`** for true async disk I/O).

### 2. Why did deleting a 30 GB log file with `rm` NOT free up disk space in `df -h`?
**Answer:**
A running process still has an open File Descriptor pointing to that file's inode. `rm` only removes the directory entry (`unlink`), while the kernel keeps the disk blocks alive until the last open FD closes (`lsof | grep deleted`). Either restart that process or truncate the live file (`: > app.log`).

### 3. What is the difference between `fsync()`, `fdatasync()`, and `O_DIRECT`?
**Answer:**
- `fsync()`: Flushes dirty file data **and all metadata** (`mtime`, size) to physical disk.
- `fdatasync()`: Flushes dirty data **and only metadata essential to read the data** (skips timestamp updates if size unchanged → faster).
- `O_DIRECT`: Bypasses the OS Kernel Page Cache completely (DB manages its own memory cache directly).

### 4. Why does `vDSO` make `gettimeofday()` / `clock_gettime()` super fast?
**Answer:**
Linux maps a read-only kernel memory page (`vDSO`) containing current clock data directly into every process's user-space memory, letting apps read the time in **User Mode with zero syscall overhead**.

### 5. Why do containers rely on BOTH Namespaces AND Cgroups—isn't one enough?
**Answer:**
They solve completely different problems: **Namespaces** isolate *visibility* (Container A can't see Container B's files, ports, or PIDs), while **Cgroups** limit *resource usage* (Container A can't consume 100% of host RAM or CPU and starve Container B). Without cgroups, an isolated container could still DoS the whole host!

---

## Part 3: Production Linux, DB & Docker Scenarios

### Scenario 1: *"You run `docker stop api-server`, it freezes for 10 seconds, and Kubernetes/Docker logs `Exit Code 137`, leaving half-written user requests dropped. Why?"*
**Interview Answer:**
`docker stop` sends `SIGTERM` to PID 1, waits 10s, and escalates to `SIGKILL` (`137`). Likely causes:
1. `Dockerfile` used **shell form** (`CMD python server.py`), making `/bin/sh` PID 1—which swallows `SIGTERM` instead of forwarding it to Python!
2. Or the app ran directly as PID 1 without registering a `SIGTERM` handler (Linux PID 1 ignores default `SIGTERM`).
- **Fix:** Use **exec form** (`CMD ["python", "server.py"]`), use `--init` / `tini`, and add a `SIGTERM` handler to drain connections cleanly before exiting `0`.

### Scenario 2: *"Your WebSocket server uses only 15% CPU and 2 GB of 16 GB RAM, yet new users suddenly fail to connect with `Too many open files` (`EMFILE`). How do you diagnose and fix it?"*
**Interview Answer:**
Every accepted WebSocket TCP connection consumes 1 File Descriptor, and the process hit its **`ulimit -n`** ceiling (often `1024` by default!).
- **Diagnose:** Check `ulimit -n`, count open FDs via `ls /proc/<pid>/fd | wc -l`, and inspect `lsof -p <pid>` to see if FDs are live WebSockets or leaked/unclosed FDs.
- **Fix:** Close any leaked sockets/files properly (`with` / `finally`), and raise soft/hard `nofile` limits (systemd `LimitNOFILE=65536` or Docker `--ulimit nofile=65536:65536`).

### Scenario 3: *"After a sudden data center power loss, your custom file-based key-value store returns `"OK"` to clients before the crash, yet the last 5 seconds of keys vanished on reboot. Why?"*
**Interview Answer:**
Your storage engine only called `write()` / `flush()`, which pushed writes into the volatile **OS Kernel Page Cache (RAM)**—not physical disk! When power died, dirty page-cache entries evaporated before the kernel flushed them.
- **Fix:** Implement **Write-Ahead Logging (WAL)** and call **`fsync()` / `fdatasync()`** on the WAL file (using **Group Commit** for high throughput) *before* returning `"OK"` to clients.

### Scenario 4: *"Redis is mostly single-threaded, yet handles 100,000+ requests/sec easily. How?"*
**Interview Answer:**
Three OS/systems reasons working together:
1. **In-memory data structures** (nanosecond RAM reads/writes, no slow disk waits during commands).
2. **I/O Multiplexing via `epoll`** (one thread monitors tens of thousands of non-blocking sockets in $O(1)$ per active socket without thread context-switch overhead or locks!).
3. **Pipelining / Sequential I/O** (if AOF/WAL persistence is enabled, it appends sequentially and batches `fsync` every second by default).
