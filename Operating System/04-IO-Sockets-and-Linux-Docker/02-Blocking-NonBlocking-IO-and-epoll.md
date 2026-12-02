# Blocking vs Non-Blocking I/O & `epoll`

## 1. 30-Second Interview Answers

- **Blocking vs Non-Blocking I/O:** *"In Blocking I/O, a thread calling `read()`/`recv()` goes to sleep until data arrives on the socket, tying up one thread per connection. In Non-Blocking I/O, the call returns immediately with `EAGAIN` if data isn't ready—and when combined with I/O Multiplexing (`epoll`), a single thread can efficiently monitor tens of thousands of connections at once."*
- **`epoll`:** *"`epoll` is Linux's scalable I/O multiplexing mechanism. Instead of scanning all $N$ open sockets on every call like `select` or `poll` ($O(N)$), `epoll` registers sockets in a kernel Red-Black Tree and maintains a Ready List via hardware/kernel callbacks—so `epoll_wait()` returns only active sockets in $O(1)$ per ready event."*

---

## 2. The Two Steps of Network I/O

When your server calls `recv(socket_fd, buf, len)`, the OS actually does **two things**:
1. **Wait for data:** Wait until packets arrive over the network into the **Kernel Socket Receive Buffer**.
2. **Copy data:** Copy bytes from the **Kernel Buffer → User Buffer** (`buf`).

---

## 3. Blocking vs Non-Blocking vs I/O Multiplexing

### Model 1: Blocking I/O (Traditional Thread-per-Connection)
```text
App Thread                         Kernel
    |--- recv(sock) -------------->| (No data yet -> Thread SLEEPS!)
    |                              | ... waiting on network ...
    |                              | Packet arrives -> copies to user buf
    |<-- returns bytes ------------| (Thread wakes up)
```
- **Pros:** Super easy code!
- **Cons (The C10K Problem):** Handling 10,000 concurrent connections requires **10,000 threads** → gigabytes of stack RAM + massive context-switch thrashing!

### Model 2: Non-Blocking I/O (`O_NONBLOCK` — Naive Busy Polling)
- `recv()` checks the kernel buffer: if empty, it immediately returns `-1` (`EAGAIN` / `EWOULDBLOCK`).
- If you put `recv()` in a `while` loop checking 10,000 sockets nonstop, you burn **100% CPU** doing useless syscalls!

### Model 3: I/O Multiplexing (`select` / `poll` / `epoll`) — How Modern Servers Scale!
Instead of polling sockets blindly, **ask the OS kernel**: *"Tell me ONLY which of my 10,000 sockets currently have data ready to read—then I'll call non-blocking `recv()` on just those!"*

---

## 4. `select` vs `poll` vs `epoll` (Interview Gold!)

| Feature | `select()` | `poll()` | `epoll` (Linux) |
| :--- | :--- | :--- | :--- |
| **Max Connections** | Hardcoded limit: **1,024 FDs** (`FD_SETSIZE`) | Unlimited (dynamic array) | Unlimited (up to `ulimit -n` / system max) |
| **User → Kernel Copy** | Copies full FD bitmask on **every call** | Copies full `pollfd` array on **every call** | Registers FD **once** via `epoll_ctl()` |
| **Kernel Scan Time** | **$O(N)$** — scans all $N$ FDs every call | **$O(N)$** — scans all $N$ FDs every call | **$O(1)$** (returns only ready FDs!) |
| **Scale under 100k idle connections** | Terrible | Terrible | **Blazing fast** (used by Nginx, Redis, `asyncio`, Go) |

### How `epoll` Works Under the Hood (3 Syscalls + 2 Data Structures)
1. **`epoll_create1()`:** Creates an `epoll` instance inside the kernel containing:
   - A **Red-Black Tree (`RB-Tree`)** storing all watched FDs ($O(\log N)$ insert/delete).
   - A **Ready List** (doubly linked list) holding FDs that currently have I/O events!
2. **`epoll_ctl(epfd, ADD/MOD/DEL, sock_fd, events)`:** Adds a socket to the RB-Tree **once** and attaches a kernel callback to that socket.
3. **When a network packet arrives:** The NIC / kernel callback automatically appends that socket to the **Ready List**.
4. **`epoll_wait(epfd, events_out, max_events, timeout)`:** Simply sleeps until the **Ready List** is non-empty, then returns **only the ready sockets**!

```text
User Space (1 Event Loop Thread)           Kernel Space (epoll instance)
--------------------------------           -----------------------------
1. epoll_ctl(ADD, fd5)  -----------------> [ Red-Black Tree: fd1..fd10000 ]
                                                   |
                                           (Packet arrives on fd5!)
                                                   v
2. epoll_wait() <--------- returns [fd5] -- [ Ready List: fd5 ]  <-- O(1) active!
3. recv(fd5)  (Non-blocking read succeeds immediately!)
```

---

## 5. Level-Triggered (LT) vs Edge-Triggered (ET) in `epoll`

Suppose a socket receives **10 KB** of data, and your app only reads **4 KB** (leaving **6 KB** unread in the kernel buffer):

| Mode | Behavior on Next `epoll_wait()` | Developer Rule |
| :--- | :--- | :--- |
| **Level-Triggered (LT)** *(Default)* | **Notifies you AGAIN immediately** because the buffer is still non-empty (`6 KB` left) | Safer & easier (used by Python `asyncio`, `select`/`poll` style) |
| **Edge-Triggered (`EPOLLET`)** | **Does NOT notify you again** until *brand-new* data arrives over the network! | Must loop `recv()` until it returns **`EAGAIN`** to drain all bytes (used by Nginx for max performance / fewer syscalls) |

---

## 6. Bonus: `epoll` vs `io_uring` (Modern Linux)

- **`epoll`** is **readiness-based** (and only works great for sockets/pipes, NOT regular disk files—disk files always report "ready" in `epoll`, so `read()` on disk can still block!).
- **`io_uring`** (Linux 5.1+) is **true asynchronous completion-based I/O** for **both Disk & Network**, using two lock-free shared ring buffers (`Submission Queue` + `Completion Queue`) mapped between user space and kernel space—allowing I/O batches with near-zero syscalls!

---

## 7. Most Asked Interview Questions & Answers

### Q1. Why can't a Blocking Thread-per-Connection server handle 50,000 concurrent connections?
**Interview Answer:**
50,000 OS threads consume gigabytes of memory just for thread stacks (often 1–8 MB virtual/committed per thread) and cause severe CPU **context-switch thrashing** and L1/L2 cache misses—especially when most connections (like WebSockets or keep-alive HTTP) sit idle 99% of the time. I/O multiplexing lets 1 thread (or 1 thread per core) handle all 50,000 connections cleanly.

### Q2. Why is `epoll` much faster than `select` and `poll` at high connection counts?
**Interview Answer:**
`select` (capped at 1,024 FDs) and `poll` force you to pass the entire array of $N$ file descriptors from user space to the kernel on every call, and the kernel must linearly scan all $N$ FDs ($O(N)$) even if only 2 sockets are active. `epoll` stores watched FDs once in a kernel Red-Black Tree and uses callbacks to push active FDs into a Ready List—so `epoll_wait()` runs in $O(\text{ready events})$ regardless of how many idle connections exist.

### Q3. What is the difference between Level-Triggered and Edge-Triggered `epoll`?
**Interview Answer:**
In **Level-Triggered** mode, `epoll_wait` keeps returning an FD as long as unread data sits in its kernel buffer. In **Edge-Triggered (`EPOLLET`)** mode, `epoll_wait` fires **only once** when new data transitions the socket from empty/old state to new data available—so you must read in a loop until `EAGAIN`, otherwise leftover bytes will stay stuck until another packet arrives.

### Q4. Can `epoll` make regular local disk file reads non-blocking?
**Interview Answer:**
No! That's a classic Linux surprise: regular files in Linux don't support non-blocking `O_NONBLOCK` semantics with `epoll`—`epoll` always treats regular files as "ready," and `read()` will still block the thread if the data isn't in the Page Cache. That's why `asyncio`/Node.js (`libuv`) offload **disk file I/O** to a background **thread pool** (or use `io_uring` on modern Linux)!

### Q5. How do Redis, Nginx, and Python `asyncio` serve tens of thousands of users on a single thread?
**Interview Answer:**
They run a single-threaded **Event Loop** backed by non-blocking sockets and **`epoll`** (on Linux; `kqueue` on macOS). The loop waits on `epoll_wait()`, handles only the few sockets that actually have ready bytes/connections without blocking, and quickly moves to the next ready socket.
