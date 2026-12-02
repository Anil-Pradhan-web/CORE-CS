# File Descriptors & `ulimit`

## 1. 30-Second Interview Answers

- **File Descriptor (FD):** *"In Linux/UNIX, 'everything is a file'—regular files, sockets, pipes, and terminals. A File Descriptor is simply a non-negative integer (`0, 1, 2, 3...`) stored in a process's FD table that acts as a handle pointing to an open resource in the kernel."*
- **`ulimit`:** *"`ulimit -n` sets the maximum number of open File Descriptors a single process is allowed to hold at once. Because every accepted network socket uses one FD, a low `ulimit -n` (like the default `1024`) causes high-traffic servers to crash or drop clients with `'Too many open files'` (`EMFILE`)."*

---

## 2. Standard File Descriptors Every Process Starts With

| FD Number | Name | Default Target | Purpose |
| :--- | :--- | :--- | :--- |
| **`0`** | `stdin` | Keyboard / Input stream | Standard input |
| **`1`** | `stdout` | Terminal screen | Standard normal output |
| **`2`** | `stderr` | Terminal screen | Standard error output |
| **`3, 4, ...`** | Custom FDs | Opened files, sockets, pipes | Assigned lowest available integer on `open()`, `socket()`, `pipe()` |

---

## 3. How Linux Tracks FDs Internally (3-Layer Table)

This 3-layer kernel structure explains several classic Linux interview questions!

```text
Process A FD Table        System-Wide Open File Table          Inode Table
+----------------+        +---------------------------+        +----------------+
| 0 (stdin)      |        |                           |        |                |
| 1 (stdout)     |        | Offset: 1024              |        | File size,     |
| 2 (stderr)     |        | Mode:   READ/WRITE        | -----> | Permissions,   |
| 3 (app.log) ---+------> | RefCount: 2               |        | Disk blocks /  |
+----------------+        +---------------------------+        | Socket struct  |
                                 ^                             +----------------+
Process B (after fork)           |
+----------------+               |
| 3 (app.log) ---+---------------+  (Parent & child share offset via same Open File entry!)
+----------------+
```

### Why This 3-Layer Design Matters
1. **Separate `open()` vs `fork()`/`dup2()`:**
   - Two separate processes calling `open("data.txt")` get **two different Open File entries** (independent read/write cursor offsets).
   - A `fork()`ed child or `dup2(1, 2)` (`> app.log 2>&1`) points both FDs to the **same Open File entry**, so both share the exact same cursor offset and don't overwrite each other!
2. **Deleted File Still Consuming Disk Space (`df` vs `du` Mystery!):**
   - Suppose a giant `app.log` (50 GB) is still open by a running service (`RefCount >= 1`), and an admin runs `rm app.log`.
   - `rm` only removes the directory link (`unlink`), **NOT** the data blocks on disk—Linux waits until the **last open FD pointing to that inode closes** before actually freeing disk space!
   - *Fix:* Either restart the process holding the deleted file (find via `lsof | grep deleted`) or truncate with `: > app.log` instead of `rm`.

---

## 4. `ulimit -n` (Open File Limits & `"Too many open files"`)

Every TCP socket accepted by your web server, Redis, or database uses **1 File Descriptor**.

### Soft Limit vs Hard Limit
- **Soft Limit (`ulimit -Sn`):** The active limit enforced on the process right now. A normal user can raise or lower it up to the Hard Limit.
- **Hard Limit (`ulimit -Hn`):** The maximum ceiling for that user/session. Only `root` (or privileged systemd/Docker config) can raise it.
- **System-Wide Limit (`/proc/sys/fs/file-max`):** Total open FDs across the entire Linux kernel.

### Classic Production Failure (`EMFILE: Too many open files`)
Suppose your Node/Go/Python server has `ulimit -n = 1024`, and **1,200 users** connect simultaneously:
- FD `0, 1, 2` = standard streams
- FDs `3..20` = config files, log files, DB pool sockets
- Next ~1,000 FDs = client sockets
- **1,005th client calls `accept()` → FAILS with `EMFILE: Too many open files`!**

### Common Causes & Fixes
1. **Legitimate high traffic:** Raise `ulimit -n` (e.g., to `65536` or `1048576` in `/etc/security/limits.conf`, systemd `LimitNOFILE=`, or Docker `--ulimit nofile=65536:65536`).
2. **File Descriptor / Socket Leak:** App opens files or HTTP connections without closing them (`close()`). Eventually *any* `ulimit` fills up! Always use `with open(...)` / `try...finally` / `defer conn.Close()`, and inspect leaked FDs using `lsof -p <pid>` or `ls -l /proc/<pid>/fd`.

---

## 5. Most Asked Interview Questions & Answers

### Q1. Why does "Everything is a file" in Linux matter for network programming?
**Interview Answer:**
Because sockets, pipes, terminals, and disk files all expose a uniform **File Descriptor** integer interface. That lets standard system calls like `read()`, `write()`, `close()`, and `epoll` work uniformly across sockets, pipes, and streams without totally separate APIs for every device type.

### Q2. What happens when a server hits `ulimit -n` ("Too many open files")?
**Interview Answer:**
New `open()`, `pipe()`, `socket()`, and `accept()` system calls immediately fail with `EMFILE`. Even though CPU and RAM look healthy, the server stops accepting new client connections or opening files until existing FDs are closed or `ulimit -n` is raised.

### Q3. What is the difference between Soft and Hard `ulimit`?
**Interview Answer:**
The **Soft limit** is what the kernel currently enforces on the process; any process can raise its own soft limit up to the **Hard limit**. The **Hard limit** is the upper ceiling—only `root` (or `CAP_SYS_RESOURCE`) can raise it.

### Q4. You ran `rm huge.log` (40 GB), yet `df -h` still shows the disk is 100% full! Why?
**Interview Answer:**
A running process still holds an open File Descriptor to `huge.log`. `rm` only unlinks the filename from the directory; the Linux kernel keeps the inode and 40 GB of data blocks allocated until the last process closes its FD (found via `lsof +L1` or `lsof | grep deleted`). Restarting that process—or truncating (`> huge.log`) instead of deleting—reclaims the space immediately.

### Q5. How do you distinguish an FD Leak from simply needing a higher `ulimit -n`?
**Interview Answer:**
Monitor `ls /proc/<pid>/fd | wc -l` (or `lsof -p <pid>`) over time. If the open FD count tracks current active users and drops back down when traffic drops, you simply need a higher `ulimit -n`. If the FD count climbs monotonically even during idle traffic and never shrinks, you have an **FD leak** (missing `close()`).
