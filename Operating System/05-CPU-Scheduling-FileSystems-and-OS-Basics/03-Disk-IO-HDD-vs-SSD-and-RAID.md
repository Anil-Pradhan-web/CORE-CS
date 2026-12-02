# Disk I/O, HDD vs SSD & RAID

## 1. 30-Second Interview Answers

- **HDD vs SSD:** *"HDDs store data on spinning magnetic platters with a moving arm, making random I/O slow due to mechanical seek and rotational delays (~5–10 ms). SSDs use electronic NAND flash with zero moving parts (~microseconds), though SSDs cannot overwrite pages in-place—requiring Wear Leveling, Garbage Collection, and the OS `TRIM` command."*
- **RAID:** *"RAID (Redundant Array of Independent Disks) combines multiple physical drives into one logical unit to boost speed (**Striping / RAID 0**), fault tolerance (**Mirroring / RAID 1**, **Parity / RAID 5 & 6**), or both (**RAID 10**)."*

---

## 2. HDD vs SSD (How Storage Hardware Works)

| Feature | HDD (Hard Disk Drive) | SSD (Solid State Drive / NVMe) |
| :--- | :--- | :--- |
| **Technology** | Spinning magnetic disk + moving read/write head | Electronic NAND flash memory chips |
| **Access Latency** | **5–10 ms** (mechanical Seek Time + Rotational Latency) | **0.02–0.1 ms** (20–100 µs; **100x+ faster!**) |
| **Random IOPS** | ~100–200 IOPS | 100,000 – 1,000,000+ IOPS (NVMe) |
| **Sequential vs Random** | Sequential way faster (no arm jump) | Random super fast, *though sequential writes still win for flash efficiency!* |
| **Failure / Wear** | Mechanical motor/head wear | Flash cells wear out after finite Program/Erase cycles |

### 3 SSD Internals That Impress Interviewers
1. **Read/Write Page vs Erase Block Mismatch:**
   NAND flash reads/writes in small **Pages (4–16 KB)**, *but can only erase in huge **Blocks (megabytes)**!* You cannot overwrite a 4 KB page directly—the SSD writes the updated page to a fresh empty spot, marks the old page invalid, and later erases whole blocks (**Garbage Collection**).
2. **Write Amplification & Wear Leveling:**
   Because erasing a block requires copying valid neighboring pages elsewhere first, writing 4 KB of user data can trigger multiple megabytes of internal flash writes (**Write Amplification**). The SSD controller rotates writes evenly across all chips (**Wear Leveling**) so one hot block doesn't die early.
3. **`TRIM` (`fstrim`):**
   When you delete a file, the OS only marks it free in the filesystem table—the SSD controller doesn't know! **`TRIM`** notifies the SSD which pages are dead so Garbage Collection doesn't waste time preserving deleted garbage, keeping write speeds fast.

---

## 3. Disk Scheduling (HDD Era vs Modern NVMe)

- **HDD Disk Scheduling (Minimize mechanical arm movement):**
  - **FCFS:** Fair, terrible seek distance if requests jump around tracks.
  - **SSTF (Shortest Seek Time First):** Picks closest track next; risks **starvation** for edge tracks.
  - **SCAN (Elevator Algorithm):** Arm sweeps back and forth like an elevator serving requests along the way.
  - **C-SCAN:** Sweeps one direction only, jumps back without serving on return → more uniform waiting times.
- **Modern NVMe SSDs (`blk-mq`):** No moving arm means seek scheduling isn't needed! Linux uses multi-queue block I/O (`blk-mq`) with per-CPU submission queues (`none` or `mq-deadline`) for huge parallelism.

---

## 4. RAID Levels (Redundant Array of Independent Disks)

| RAID Level | Technique | Min Disks | Usable Capacity ($N$ disks) | Fault Tolerance (Can Survive) | Read / Write Speed | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RAID 0** | **Striping** (splits blocks across disks) | 2 | $100\%$ ($N \times \text{size}$) | **0 disks** (1 failure loses ALL data!) | Fastest Read & Write | Scratch space, video rendering caches |
| **RAID 1** | **Mirroring** (exact copy on 2+ disks) | 2 | $50\%$ | $1$ disk (in 2-disk pair) | Fast Read / Normal Write | OS boot drives, small critical databases |
| **RAID 5** | Striping + **Single Parity** | 3 | $(N-1)/N$ | **1 disk** | Fast Read / **Slow Write** (parity penalty) | Read-heavy file servers, archival storage |
| **RAID 6** | Striping + **Double Parity** | 4 | $(N-2)/N$ | **2 disks** simultaneously | Fast Read / Slower Write | Large capacity arrays where rebuild takes long |
| **RAID 10 (1+0)** | **Striped Mirrors** (Mirror pairs, then Stripe) | 4 | $50\%$ | **1 disk per mirror pair** | **Very Fast Read & Write** | **Production OLTP Databases** (Postgres, MySQL) |

---

## 5. Most Asked Interview Questions & Answers

### Q1. Why is an SSD still faster on sequential writes than random writes even with zero moving parts?
**Interview Answer:**
Even though SSDs don't have a spinning platter or seek arm, NAND flash can only **erase at large Block granularity** while writing at small Page granularity. Random small writes scatter updates across many blocks—triggering heavy internal **Garbage Collection and Write Amplification**. Sequential appends fill clean blocks cleanly and minimize erase overhead.

### Q2. What is the `TRIM` command on SSDs, and why does it matter?
**Interview Answer:**
When an OS deletes a file, it normally only removes the filesystem pointer without telling the storage drive. Without `TRIM`, the SSD controller keeps treating deleted blocks as valid data and copies them around during internal Garbage Collection—slowing future writes and wearing out flash. `TRIM` informs the SSD which blocks are genuinely free.

### Q3. Why do production databases prefer RAID 10 over RAID 5?
**Interview Answer:**
RAID 5 suffers from the **write penalty**: every small random database write requires reading old data + old parity, computing new parity, and writing both back. Worse, rebuilding a failed multi-terabyte RAID 5 disk stresses the remaining disks heavily, risking a second failure! **RAID 10** mirrors + stripes with zero parity math, faster writes, and rapid rebuilds.

### Q4. If you have 4 × 2 TB drives in RAID 5 vs RAID 10, how much usable storage do you get?
**Interview Answer:**
- **RAID 5:** $(4 - 1) \times 2\text{ TB} = \mathbf{6\text{ TB}}$ usable (survives 1 disk failure).
- **RAID 10:** $(4 / 2) \times 2\text{ TB} = \mathbf{4\text{ TB}}$ usable (survives 1 failure per mirror pair, and much faster writes/rebuilds).

### Q5. Remember: Is RAID a replacement for Backups?
**Interview Answer:**
**No!** RAID protects against **hardware disk failure** (a physical drive dying). If you accidentally run `DROP TABLE users;` or ransomware encrypts a file, RAID instantly mirrors/stripes that deletion or corruption across all drives! Always keep separate off-site/immutable backups.
