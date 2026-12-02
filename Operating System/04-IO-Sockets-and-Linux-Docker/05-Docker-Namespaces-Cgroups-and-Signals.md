# Docker (`namespaces` + `cgroups`) & Signals (`SIGTERM` vs `SIGKILL`)

## 1. 30-Second Interview Answers

- **Docker Internals:** *"A Docker container is NOT a virtual machine—it is a normal Linux process running directly on the shared Host Linux Kernel. It achieves isolation using **Linux Namespaces** (controlling what the process can see, like its own PIDs, network, and filesystem) and resource limits using **Linux Cgroups** (controlling how much CPU, RAM, and I/O it can use)."*
- **`SIGTERM` vs `SIGKILL`:** *"`SIGTERM` (`15`) is a polite shutdown signal that an app can catch to finish in-flight requests and close DB connections cleanly. `SIGKILL` (`9`) is an uncatchable kernel kill that terminates the process immediately. `docker stop` sends `SIGTERM`, waits 10 seconds, and then sends `SIGKILL` if the app hasn't exited."*

---

## 2. Containers vs Virtual Machines (No Hypervisor!)

```text
Virtual Machine (VM)                        Docker Container
+---------------+ +---------------+         +---------------+ +---------------+
|     App 1     | |     App 2     |         |     App 1     | |     App 2     |
|   Libs/Bins   | |   Libs/Bins   |         |   Libs/Bins   | |   Libs/Bins   |
|  Guest OS     | |  Guest OS     |         +---------------+ +---------------+
|  (Full Kernel)| |  (Full Kernel)|             (Isolated by Namespaces & Cgroups)
+---------------+ +---------------+         +-----------------------------------+
|          Hypervisor             |         |         Container Engine          |
+---------------------------------+         +-----------------------------------+
|            Host OS              |         |         Shared Host OS Kernel     |
+---------------------------------+         +-----------------------------------+
|            Hardware             |         |             Hardware              |
+---------------------------------+         +-----------------------------------+
```

- **VM:** Boots an entire separate OS kernel per VM → GBs of RAM overhead, takes seconds/minutes to boot, strongest hardware isolation.
- **Container:** Shares the Host OS kernel → MBs of overhead, boots in milliseconds, lightweight isolation via **Namespaces + Cgroups + OverlayFS**.

---

## 3. How Docker Works: Namespaces + Cgroups

### A. Linux Namespaces ("What Can I See?") — Isolation
Namespaces wrap global system resources so each container thinks it has the machine to itself:

| Namespace | What It Isolates | Example Inside Container |
| :--- | :--- | :--- |
| **`pid`** | Process IDs | App sees itself as **PID 1** and cannot see host processes |
| **`net`** | Network interfaces, IPs, ports, routing | Gets its own virtual `eth0`, `localhost`, and port `8080` |
| **`mnt`** | Filesystem mount points | Container sees its own `/` root (from Docker image layers via **OverlayFS**) |
| **`uts`** | Hostname and domain name | `hostname` returns the container ID instead of host machine name |
| **`ipc`** | Shared memory & POSIX message queues | Prevents Container A from opening Container B's shared memory |
| **`user`** | User & Group IDs | Container `root` (`UID 0`) maps to an unprivileged user on the host |

### B. Linux Cgroups — Control Groups ("How Much Can I Use?") — Resource Limits
Without cgroups, one buggy container running `while True: alloc()` or a fork bomb would starve the entire host server!

- **CPU:** `--cpus="1.5"` limits CPU bandwidth so one container doesn't hog all host cores.
- **Memory:** `--memory="512m"` caps RAM usage. Exceeding it triggers the **cgroup OOM Killer** (`Exit Code 137` / `OOMKilled`), even if the host has plenty of free RAM!
- **PIDs:** `--pids-limit=200` stops a fork bomb inside one container from exhausting the host's process table.
- **Block I/O:** Caps disk read/write bandwidth (IOPS/MBps).

---

## 4. Linux Signals: `SIGTERM` vs `SIGKILL` (and `SIGINT`)

| Signal | Number | Trigger | Can Be Caught / Handled? | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **`SIGINT`** | `2` | Pressing `Ctrl + C` in terminal | **Yes** | Interactive user cancel / graceful dev shutdown |
| **`SIGTERM`** | `15` | `kill <pid>`, `docker stop`, Kubernetes Pod eviction | **Yes** (graceful shutdown!) | **Standard production shutdown** (finish active HTTP requests, flush logs, close DB pool) |
| **`SIGKILL`** | `9` | `kill -9 <pid>`, OOM Killer, `docker stop` timeout | **NO** (kernel kills instantly!) | Last resort for frozen/unresponsive processes |

---

## 5. Graceful Shutdown in Docker & The Famous "PID 1 Trap"

### How `docker stop` Works
1. Docker sends **`SIGTERM`** to **PID 1** inside the container.
2. Docker waits up to **`10 seconds`** (default; Kubernetes waits `30s` `terminationGracePeriodSeconds`).
3. If the process is still running after the grace period → Docker sends **`SIGKILL`**, forcing an ugly immediate crash (`Exit Code 137`)!

### Two Huge Docker PID 1 Traps (Interview Gold!)

1. **Shell Form vs Exec Form in `Dockerfile`:**
   ```dockerfile
   # BAD (Shell form): Runs `/bin/sh -c "python app.py"` as PID 1!
   # `/bin/sh` does NOT forward SIGTERM to python -> hangs 10s -> SIGKILL!
   CMD python app.py

   # GOOD (Exec form): Runs `python` directly as PID 1 -> receives SIGTERM!
   CMD ["python", "app.py"]
   ```
2. **Linux PID 1 Signal & Zombie Rule:**
   On Linux, the kernel protects **PID 1** by **ignoring default `SIGTERM`/`SIGINT` behavior** unless PID 1 explicitly installs a signal handler—and PID 1 is also responsible for reaping orphaned zombie child processes (`wait()`)!
   - **Production fix:** Run your container with `docker run --init` (or `tini`) as PID 1, which properly forwards `SIGTERM` to your app and reaps any zombie child processes!

### Clean Python Graceful Shutdown Pattern
```python
import signal
import sys

running = True

def handle_sigterm(signum, frame):
    global running
    print("SIGTERM received: draining in-flight requests and closing DB pool...")
    running = False

signal.signal(signal.SIGTERM, handle_sigterm)
signal.signal(signal.SIGINT, handle_sigterm)
```

---

## 6. Most Asked Interview Questions & Answers

### Q1. How is a Docker container different from a Virtual Machine?
**Interview Answer:**
A Virtual Machine virtualizes hardware and boots an entire separate Guest OS kernel per VM, consuming gigabytes of RAM and seconds to start. A Docker container shares the **Host Linux Kernel** and runs as an isolated user-space process using **Namespaces** (isolation of PIDs, network, filesystem) and **Cgroups** (CPU/RAM/PID limits)—making containers start in milliseconds with minimal overhead.

### Q2. Explain the roles of `Namespaces` vs `Cgroups` in Docker.
**Interview Answer:**
- **Namespaces** handle **isolation (visibility)**—controlling what a container can *see* (`pid`, `net`, `mnt`, `ipc`, `uts`, `user`), so each container thinks it has its own OS, network, and process tree.
- **Cgroups** handle **resource accounting and limits**—controlling how much CPU, memory, disk I/O, and PIDs a container can *consume* so one noisy neighbor can't crash the host.

### Q3. What is the difference between `SIGTERM` and `SIGKILL`?
**Interview Answer:**
`SIGTERM` (`15`) is a catchable termination request—apps can register a signal handler to stop accepting new traffic, finish in-flight requests, flush buffers, and close DB connections cleanly before exiting. `SIGKILL` (`9`) goes straight to the kernel and terminates the process immediately without giving it any chance to clean up; it cannot be caught or ignored.

### Q4. Why does `docker stop` sometimes take exactly 10 seconds and exit with code `137`?
**Interview Answer:**
`docker stop` sends `SIGTERM` to the container's **PID 1** and waits 10 seconds before forcefully sending `SIGKILL` (`128 + 9 = 137`). A 10-second hang almost always happens because:
1. The Dockerfile used **shell form** (`CMD python app.py`), so `/bin/sh` became PID 1 and failed to forward `SIGTERM` to the Python process, OR
2. The app ran directly as PID 1 without registering a `SIGTERM` handler (since Linux PID 1 suppresses default `SIGTERM` termination!).

### Q5. Why is using `tini` or `docker run --init` recommended for multi-process containers?
**Interview Answer:**
When your app spawns subprocesses (like `ffmpeg` or worker processes), if a parent exits early, orphans get reparented to **PID 1**. Most application runtimes (like Node or Python) don't run a `wait()` loop for unknown orphaned children, causing **zombie processes** to pile up, and PID 1 ignores default `SIGTERM`. A lightweight init binary like `tini` handles both cleanly: it forwards signals to your app and reaps zombie children.
