# Most Asked Interview Questions: CPU Scheduling, File Systems & OS Basics

Use this sheet for **quick 10-minute revision** before Core CS, OS, Systems, or SRE interviews. For full details, check the individual files in this folder:
- [CPU Scheduling Algorithms](./01-CPU-Scheduling-Algorithms.md)
- [File Systems, Inodes & Links](./02-File-Systems-Inodes-and-Links.md)
- [Disk I/O, HDD vs SSD & RAID](./03-Disk-IO-HDD-vs-SSD-and-RAID.md)
- [OS Booting, Kernel Architectures & DMA](./04-OS-Booting-and-Kernel-Architectures.md)
- [Linux Commands & Performance Cheat Sheet](./05-Linux-Commands-and-Performance-CheatSheet.md)

---

## Part 1: Rapid-Fire One-Liners

1. **Convoy Effect?**
   In non-preemptive FCFS scheduling, short I/O-bound tasks get stuck queuing behind one slow CPU-heavy task.
2. **How does Linux CFS schedule tasks?**
   Tracks each task's `vruntime` in a Red-Black Tree and picks the leftmost node (smallest `vruntime`—least CPU received so far).
3. **Where does a filename live in Linux?**
   Inside the **Directory entry** (`filename → inode_number`), NOT inside the Inode!
4. **Hard Link vs Soft Link after `rm original`?**
   Hard link keeps working (same Inode, link count decrements); Soft link becomes a broken/dangling symlink.
5. **What is `TRIM` on SSDs?**
   OS signal telling the SSD controller which deleted blocks are free so Garbage Collection stops copying dead data and preserves speed/lifespan.
6. **RAID 5 vs RAID 10 for databases?**
   RAID 10—no parity calculation write penalty, survives drive failures per mirror pair, and rebuilds much faster.
7. **Linux Boot Sequence?**
   Power → BIOS/UEFI (POST) → Bootloader (GRUB) → Kernel + `initramfs` → Mount `/` → **`PID 1` (`systemd`/`init`)**.
8. **Monolithic vs Microkernel?**
   Monolithic puts drivers/FS/network in Ring 0 for max speed (Linux); Microkernel puts them in User Mode for max fault isolation at IPC cost.
9. **What is DMA?**
   Direct Memory Access lets disk/network hardware copy bulk data straight to/from RAM without involving the CPU for each byte.
10. **`available` vs `free` in `free -h`?**
    `free` ignores reclaimable OS Page Cache; **`available`** shows true usable RAM before swapping.

---

## Part 2: Tricky Conceptual Questions

### 1. Why does SJF/SRTF give minimum average waiting time, yet general OSes don't use it purely?
**Answer:**
Mathematically, running shorter jobs first clears more tasks out of the Ready Queue earliest (minimizing average waiting time). However, OSes don't know exact future CPU burst durations ahead of time, and pure SJF can **starve** long jobs indefinitely whenever short tasks keep arriving.

### 2. Why is `Round Robin` with a 0.01 ms time quantum terrible for performance?
**Answer:**
A tiny time quantum forces the CPU to perform thousands of extra **context switches** per second. If context switch overhead takes ~5–10 µs plus huge indirect **CPU cache and TLB misses**, the CPU wastes most of its time switching instead of executing user code.

### 3. Why can't users create Hard Links across different partitions or to directories?
**Answer:**
- **Across partitions:** Inode numbers are unique *only inside a single filesystem* (Inode `#402` on Drive A means something completely different on Drive B).
- **To directories:** Linking a subfolder back to an ancestor would create infinite **directory cycles**, breaking traversal tools (`find`, `du`, `tar`) and reference counting!

### 4. Why does SSD performance drop when an SSD gets 95%+ full without `TRIM`?
**Answer:**
Flash memory must erase large blocks before writing new pages. When an SSD is nearly full (or lacks `TRIM` info), the controller struggles to find clean erased blocks and has to constantly read, copy valid pages, erase, and rewrite (**high Write Amplification**)—making writes dramatically slower.

### 5. Why is `PID 1` (`systemd`) never allowed to crash, and what else does it do besides starting services?
**Answer:**
If `PID 1` dies, the Linux kernel immediately **panics** because the system's root process tree and service supervisor are gone. Beyond booting services, `PID 1` automatically **adopts and reaps (`wait()`) all orphaned child processes** so zombie PIDs don't leak across the system.

---

## Part 3: Real-World Linux & Infrastructure Scenarios

### Scenario 1: *"Your app crashes with `No space left on device` when creating a tiny 500-byte temp file, yet `df -h` shows 45 GB free. Why?"*
**Interview Answer:**
Run **`df -i`**! The filesystem ran out of **Inodes** (100% `IUse%`). Millions of tiny files (e.g., forgotten session files, small cache files, or cron mail logs) consumed every available Inode slot allocated when the partition was formatted, leaving gigabytes of data blocks unusable.

### Scenario 2: *"A Linux web server has `load average: 24.0` on an 8-core CPU, `top` shows `%us` = 4%, `%sy` = 2%, and `%wa` = 85%. What's wrong?"*
**Interview Answer:**
`%wa = 85%` (I/O Wait) paired with high Load Average and tiny user CPU means tasks are stuck in **`D` state (Uninterruptible Sleep)** waiting on slow or failing storage (e.g., saturated disk queue, dying HDD/SSD, or hung NFS network mount). Check **`iostat -xz 1`** and `ps aux | grep " D "` to pinpoint the bottlenecked disk/mount.

### Scenario 3: *"A backend engineer insists your microservice is leaking memory because `free -h` shows `free` = 200 MB out of 32 GB after running for a week. How do you verify if there's actually a leak?"*
**Interview Answer:**
Explain that Linux uses spare RAM for **`buff/cache` (OS Page Cache)**, so `free` will always look low on an active server! Check **`available`** in `free -h` first, and check the service's actual **`RES` (RSS)** memory over time in `top`/`ps` (plus `vmstat 1` swap activity). A real memory leak shows the process's `RES` climbing steadily toward cgroup/system limits while `available` shrinks.

### Scenario 4: *"You are provisioning storage for a write-heavy PostgreSQL database on 4 physical NVMe drives. Would you pick RAID 0, RAID 5, or RAID 10?"*
**Interview Answer:**
**RAID 10**!
- **RAID 0** gives 0 fault tolerance—1 dead drive destroys the database.
- **RAID 5** suffers a parity calculation write penalty on random DB writes and risks a second drive failure during slow multi-TB parity rebuilds.
- **RAID 10** gives fast striped reads & writes with zero parity overhead and survives 1 drive failure per mirror pair with fast rebuilds (while still remembering RAID is **not** a substitute for DB backups!).
