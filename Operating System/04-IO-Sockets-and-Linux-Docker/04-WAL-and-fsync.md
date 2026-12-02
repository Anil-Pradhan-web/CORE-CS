# Write-Ahead Logging (WAL) & `fsync`

## 1. 30-Second Interview Answers

- **`fsync()`:** *"Calling `write()` only copies data into the OS Kernel Page Cache in volatile RAM—it is NOT safely on disk yet! `fsync(fd)` forces the OS to flush dirty data pages and file metadata down to the physical SSD/HDD and blocks until the storage device confirms persistence."*
- **WAL (Write-Ahead Logging):** *"Write-Ahead Logging is a database durability technique where every modification is first appended sequentially to a log file on disk and `fsync()`ed **before** updating the main B-Tree/data pages. This turns slow random writes into fast sequential writes and guarantees crash recovery without data corruption."*

---

## 2. The Dirty Secret of `write()` and `flush()`

Many developers think `f.write("paid $100"); f.flush()` means *"Safely saved on disk!"* **Wrong!**

```text
Application Buffer (User RAM)
       |
       |  f.flush()  (or C write() syscall)
       v
OS Kernel Page Cache (Kernel RAM — VOLATILE! Lost on power outage / kernel crash!)
       |
       |  fsync(fd)  (or OS background pdflush every ~5–30 seconds)
       v
Physical Disk / SSD Controller (Non-volatile durable storage)
```

- **`f.flush()` (Python / C `fflush()`):** Only pushes bytes from your app's user-space memory into the **OS Kernel Page Cache (RAM)**. If the server loses power 1 second later, **data is GONE**!
- **`fsync(fd)`:** Tells the kernel: *"Write every dirty page of `fd` AND its metadata (file size, block pointers) to physical disk right now, issue a disk cache flush, and do NOT return until it is safely persisted!"*

### `fsync()` vs `fdatasync()` vs `O_DIRECT`

| Mechanism | What It Does | Speed vs Durability |
| :--- | :--- | :--- |
| **`fsync(fd)`** | Flushes file data **+ all metadata** (file size, timestamps like `mtime`) to physical disk | Strongest standard durability; slightly slower due to extra metadata writes |
| **`fdatasync(fd)`** | Flushes file data **+ only essential metadata** needed to read data (skips `mtime` updates if size didn't change) | **Faster** than `fsync()` with equal crash durability (widely used by DBs!) |
| **`O_DIRECT`** | Bypasses the **OS Page Cache** completely (transfers straight between user buffer and disk) | Used by DBs (like MySQL InnoDB) that manage their own buffer pool to avoid double-caching |

---

## 3. Why Databases Need Write-Ahead Logging (WAL)

Suppose a user runs `UPDATE accounts SET balance = balance - 500 WHERE id = 42`. Updating the B-Tree index + table page directly on disk has **two huge problems**:
1. **Slow Random I/O:** B-Tree nodes and table rows live scattered at random locations across a 100 GB file—random disk writes are much slower than sequential appends.
2. **Torn / Corrupt State on Crash:** If a transaction modifies 3 pages and power dies after writing 1 page, the database is corrupted!

### The WAL Golden Rule
> **Always append the change description to the sequential WAL file and `fsync()` it BEFORE modifying the main data pages on disk!**

```text
Client: COMMIT Transaction
   |
   +--> 1. Append log record ("Tx9: id=42, -500") to WAL file (Sequential Write!)
   +--> 2. Call fsync(wal_fd) -> Safely persisted on SSD!
   +--> 3. Return "COMMIT SUCCESS!" to Client immediately!
   |
   +--> 4. (Later, in background) Update dirty B-Tree pages in RAM & flush lazily (Checkpointing)
```

### How Crash Recovery Works with WAL
If the server crashes at Step 3 or 4 before B-Tree pages reach disk:
- When the database restarts, it reads the WAL from the last **Checkpoint**:
  - **Committed transactions** in the WAL whose B-Tree pages hadn't been flushed yet → **REDO** (replay them!) → **Durability (`D` in ACID) guaranteed!**
  - **Uncommitted transactions** (crashed before commit record) → **UNDO** / ignore → **Atomicity (`A` in ACID) guaranteed!**

### Who Uses WAL in Production?
- **PostgreSQL** (`pg_wal`), **MySQL InnoDB** (Redo Log), **SQLite** (`PRAGMA journal_mode=WAL`), **RocksDB/LSM-Trees** (WAL + MemTable), **Redis** (`AOF` Append-Only File), **Kafka** (append-only commit logs).

---

## 4. Important Optimization: Group Commit

Calling `fsync()` after *every single* tiny transaction can limit an SSD to a few thousand commits/sec (since `fsync()` waits for physical storage confirmation).
- **Group Commit (Batch `fsync`):** If 50 concurrent threads commit within the same 1 millisecond window, PostgreSQL/MySQL write all 50 WAL records into the log buffer and perform **one single `fsync()`** for all 50 transactions together—skyrocketing throughput while keeping full ACID durability!

*(Note: Redis AOF also exposes a classic speed vs durability knob: `appendfsync always` = safe every write, slow; `appendfsync everysec` = `fsync` once per second, fast, max ~1s data loss risk; `appendfsync no` = let OS flush lazily.)*

---

## 5. Most Asked Interview Questions & Answers

### Q1. If my code calls `write()` and doesn't crash, why could data still be lost on a power outage?
**Interview Answer:**
Because `write()` (and language `flush()`) only copies bytes into the **OS Kernel Page Cache** in volatile RAM for speed, returning immediately while the OS schedules physical disk writes lazily seconds later. To guarantee data survives sudden power loss, you must call `fsync()` or `fdatasync()`.

### Q2. What is the difference between `fsync()` and `fdatasync()`?
**Interview Answer:**
`fsync()` flushes both dirty file data and **all** file metadata (including non-critical timestamps like `mtime`). `fdatasync()` flushes dirty data and **only metadata strictly required to retrieve that data** (such as a changed file size), skipping timestamp updates—saving an extra metadata disk I/O when appending or overwriting pre-allocated WAL files.

### Q3. How does Write-Ahead Logging (WAL) make databases BOTH faster AND crash-safe?
**Interview Answer:**
- **Faster:** Instead of immediately doing slow random writes across scattered B-Tree data files at commit time, the DB only performs a fast **sequential append** to the WAL file and defers data-page writes to background checkpoints.
- **Crash-safe:** Because the WAL entry is `fsync()`ed before acknowledging commit, if power fails before B-Tree pages hit disk, the DB simply replays the WAL on startup (**REDO**).

### Q4. Why do people say "Kafka / WAL relies on sequential I/O"? Isn't SSD random access fast anyway?
**Interview Answer:**
Even on modern NVMe SSDs, **sequential writes** are still much faster and friendlier than random writes! Sequential appends minimize SSD internal write amplification / erase-block overhead, allow effortless OS write coalescing/prefetching, and avoid scattered dirty page tracking—enabling much higher sustained throughput.

### Q5. What is Group Commit in databases?
**Interview Answer:**
Since every `fsync()` pays physical disk flush latency, committing transactions one `fsync()` at a time creates a bottleneck. With **Group Commit**, the database collects multiple concurrent transactions waiting to commit, writes all their WAL records together, and performs **one shared `fsync()`**—multiplying write throughput without sacrificing ACID durability.
