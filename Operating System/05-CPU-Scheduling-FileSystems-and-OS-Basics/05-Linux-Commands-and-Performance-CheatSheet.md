# Linux Commands & Performance Troubleshooting Cheat Sheet

This note connects everything from **Topics 1–5** to real-world Linux terminal commands asked in **Backend, SRE, and DevOps interviews**.

---

## 1. 30-Second Interview Answer
> *"When debugging a slow Linux server, I check **CPU & Load Average** (`top`, `uptime`, `vmstat`), **Memory & OOM/Swap** (`free -h`, `dmesg`), **Disk & Inodes** (`df -h`, `df -i`, `iostat`), **Open FDs & Sockets** (`lsof`, `ss`, `ulimit -n`), and live **System Calls** (`strace`). Looking at both CPU % and I/O wait tells you immediately whether the bottleneck is CPU, RAM thrashing, or disk/network I/O."*

---

## 2. Quick Command Map by OS Subsystem

| Subsystem | Key Commands | What to Look For in Production |
| :--- | :--- | :--- |
| **CPU & Load** | `uptime`, `top` / `htop`, `mpstat -P ALL 1` | Load average vs CPU cores; `%us` (user), `%sy` (kernel/syscalls), `%wa` (I/O wait!) |
| **Memory & Swap** | `free -h`, `vmstat 1`, `dmesg -T \| grep -i oom` | Check **`available`** (not `free`!), `si`/`so` swap rates (Thrashing), OOM kills |
| **Disk & Inodes** | `df -h`, `df -i`, `du -sh *`, `iostat -xz 1` | Disk full, **Inode full (`df -i`)**, `%util` & `await` disk latency |
| **Processes & FDs** | `ps aux`, `lsof -p <pid>`, `lsof \| grep deleted` | Zombie processes (`Z`), uninterruptible I/O (`D`), leaked FDs, deleted open logs |
| **Network & Sockets** | `ss -tulnp`, `ss -s`, `tcpdump` | Listening ports, `TIME_WAIT` / `CLOSE_WAIT` buildup, socket counts |
| **Syscalls (Deep Debug)** | `strace -p <pid>` / `strace -c <cmd>` | See exact syscall where a hung process is stuck (`futex`, `read`, `epoll_wait`) |

---

## 3. Two Famous Linux Metrics That Trip Up Candidates

### A. Understanding **Load Average** (`uptime` → `load average: 8.50, 7.20, 5.10`)
- Those 3 numbers are the **1-min, 5-min, and 15-min** averages of how many processes are either:
  1. **Runnable (`R` state)** — running or waiting in the CPU queue, **PLUS**
  2. **Uninterruptible Sleep (`D` state)** — typically blocked waiting on **Disk / NFS I/O**!
- **How to interpret it (compare to CPU core count!):**
  - On a **4-core machine**, Load Average `4.0` ≈ 100% utilized; `8.0` = 2× saturated queue!
  - **High Load Average + High `%us` CPU:** Real CPU saturation (too many compute threads).
  - **High Load Average + Low CPU % + High `%wa`:** **Disk / I/O bottleneck** (processes stuck in `D` state waiting on storage)!

### B. Understanding `free -h` ("Linux Ate My RAM!")
```text
               total        used        free      shared  buff/cache   available
Mem:            16Gi       4.2Gi       0.8Gi       0.2Gi        11.0Gi        11.5Gi
```
- Beginners panic seeing `free = 0.8Gi` on a 16 GB box!
- **Reality:** Linux aggressively puts spare RAM to good use as **OS Page Cache (`buff/cache = 11.0Gi`)** to speed up disk reads, and instantly gives it back whenever apps need RAM!
- Always look at **`available`** (`11.5Gi`), **NOT `free`** (`0.8Gi`), to judge real memory headroom.

---

## 4. Classic Production Investigation Playbook ("The Server Is Slow!")

1. **`uptime` / `top`:** Check Load Average vs CPU cores, `%us` vs `%sy` vs `%wa`, and look for top CPU/RAM (`RES`) processes.
2. **`free -h` & `vmstat 1`:** Check `available` RAM and verify `si`/`so` (swap in/out) aren't spiking (**Thrashing**), and check `cs` (context switches).
3. **`iostat -xz 1` & `df -h` / `df -i`:** Check disk `await` latency and verify neither blocks (`df -h`) nor inodes (`df -i`) hit 100%.
4. **`ss -s` & `lsof -p <pid> | wc -l`:** Check socket leaks (`CLOSE_WAIT` means app forgot to close sockets!) and FD count vs `ulimit -n`.
5. **`strace -p <pid>`:** If one worker is frozen at 0% CPU, inspect which syscall it is blocked on (e.g., stuck waiting on `futex` lock or slow `connect()`/`read()`).

---

## 5. Most Asked Interview Questions & Answers

### Q1. On a 4-core server, `uptime` shows `load average: 12.0`, yet `top` says CPU is only 5% busy. What is happening?
**Interview Answer:**
Linux Load Average includes both runnable processes **and** processes in **Uninterruptible Sleep (`D` state)** waiting on disk/NFS I/O. A load average of 12 with 5% CPU usage means dozens of processes are blocked waiting on slow storage or a dead NFS mount (confirmed by high `%wa` in `top` or high `await` in `iostat`), NOT waiting for CPU!

### Q2. Why does `free -h` show almost 0 MB under the `free` column on a healthy Linux server?
**Interview Answer:**
Unused RAM is wasted RAM—Linux automatically uses spare physical RAM for the **Kernel Page Cache (`buff/cache`)** to accelerate file reads. That cache is immediately reclaimable by applications whenever needed, which is why **`available`**—not `free`—shows how much memory is truly available before swapping or OOM occurs.

### Q3. You see hundreds of sockets stuck in `CLOSE_WAIT` in `ss`. What does that indicate?
**Interview Answer:**
`CLOSE_WAIT` means the **remote peer already closed** the TCP connection (sent `FIN`), and the OS is waiting for **your local application** to call `close()` on its socket File Descriptor. A pileup of `CLOSE_WAIT` sockets almost always indicates a **socket/FD leak bug in your application code** (missing `close()` or `with` block)—which will eventually hit `ulimit -n`!

### Q4. How do you find out why a running process appears completely frozen?
**Interview Answer:**
Run `ps -o pid,stat,wchan -p <pid>` or attach **`strace -p <pid>`** (and inspect thread stack traces/dumps if Python/Java/Go). `strace` immediately reveals if the process is hung inside a blocking `futex()` (deadlock on a lock), `read()` on an unresponsive DB/socket, or `D` state disk I/O.

### Q5. What is the difference between `df -h` and `du -sh`?
**Interview Answer:**
`df` queries the **filesystem superblock** for overall free blocks and total usage across the mounted partition (instant). `du` walks the **directory tree** summing sizes of visible files. They diverge when a deleted file is still held open by a running process (`df` counts it as used, `du` cannot see it!).
