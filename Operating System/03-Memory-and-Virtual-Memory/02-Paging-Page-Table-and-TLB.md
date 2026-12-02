# Paging, Page Table & TLB

## 1. 30-Second Interview Answers

- **Paging:** *"Paging is a memory management scheme where virtual memory is split into fixed-size blocks called Pages (typically 4 KB) and physical RAM is split into equal blocks called Frames. Any virtual page can be placed into any free physical frame, eliminating external fragmentation."*
- **Page Table:** *"A Page Table is a per-process data structure stored in RAM that maps each Virtual Page Number (VPN) to its Physical Frame Number (PFN), along with permission and status flags."*
- **TLB:** *"The TLB (Translation Lookaside Buffer) is a tiny, ultra-fast hardware cache inside the MMU that caches recent Virtual-to-Physical page translations so the CPU doesn't have to walk the Page Table in slow RAM on every memory access."*

---

## 2. Why Paging? (Internal vs External Fragmentation)

Before paging, OSes tried allocating whole variable-sized contiguous blocks per process:
- **External Fragmentation:** Over time, RAM fills with tiny scattered free holes (e.g., 10 MB total free RAM, but split into ten 1 MB gaps—so a 4 MB process fails to fit!).
- **How Paging Solves It:** Because every **Page** (virtual) and **Frame** (physical) is the exact same size (usually **4 KB**), *any* free frame can hold *any* page. **Zero external fragmentation!**

| Fragmentation Type | Meaning | Happens in Paging? |
| :--- | :--- | :--- |
| **External Fragmentation** | Total free RAM exists, but is split into non-contiguous chunks too small to use | **No** (completely eliminated by fixed-size frames!) |
| **Internal Fragmentation** | Allocated fixed block is slightly larger than needed, leaving wasted space inside it | **Yes, small** — only on the *last* page of a segment (average ~2 KB per region for 4 KB pages) |

---

## 3. Address Translation: Virtual Address → Physical Address

With **4 KB (`2^12` bytes)** pages, the lower **12 bits** of an address are the **Offset** inside the page, and the upper bits are the **Page Number**:

```text
Virtual Address (e.g., 32-bit):
+------------------------------------+-------------------------+
|    Virtual Page Number (20 bits)   |   Page Offset (12 bits) |
+------------------------------------+-------------------------+
                  |                               |
                  v (Look up in TLB / Page Table) | (Copied UNCHANGED!)
                  v                               |
+------------------------------------+            |
|   Physical Frame Number (PFN)      |            |
+------------------------------------+            |
                  |                               |
                  +---------------+---------------+
                                  v
+------------------------------------+-------------------------+
|    Physical Frame Number (PFN)     |   Page Offset (12 bits) |  = Physical Address
+------------------------------------+-------------------------+
```

### Simple Numerical Intuition
Suppose Page Size = **4 KB (4096 bytes)**, and Virtual Address = **8200**:
- `Page Number = 8200 // 4096 = 2`
- `Offset = 8200 % 4096 = 8`
- Suppose Page Table says `Page 2 → Frame 7`:
- `Physical Address = (7 × 4096) + 8 = 28,680`!

---

## 4. What Is Inside a Page Table Entry (PTE)?

Each process has its own Page Table (pointed to by a CPU register like `CR3` on x86). Each entry holds:

| Field | Purpose |
| :--- | :--- |
| **Physical Frame Number (PFN)** | Which physical RAM frame holds this page |
| **Present / Valid bit (`1`/`0`)** | Is this page currently in RAM? If `0`, accessing it triggers a **Page Fault**! |
| **Read / Write / Execute (`R/W/X`)** | Hardware memory protection (e.g., writing to read-only code triggers a Segfault) |
| **Dirty / Modified bit** | Set to `1` by hardware when written to (tells OS: *"Write this back to disk before evicting!"*) |
| **Accessed / Reference bit** | Set to `1` when read/written (used by LRU / Clock page replacement!) |
| **User / Kernel bit** | Prevents user code from reading kernel memory pages |

### Why Multi-Level Page Tables?
Suppose a 32-bit system uses a flat (1-level) page table with 4 KB pages (`2^20` = ~1 million pages × 4 bytes = **4 MB per process**). On a **64-bit** system, a flat page table would need **terabytes of RAM per process**—impossible!

**Solution: Hierarchical / Multi-Level Page Table** (like a tree, e.g., 4-level paging on x86-64: PML4 → PDPT → PD → PT):
- The OS only creates lower-level page tables for virtual address ranges the process **actually uses** (code, stack, heap)—leaving huge unused virtual gaps completely unallocated!

---

## 5. How the TLB Works (TLB Hit vs TLB Miss)

Without a TLB, reading one variable in RAM requires **2+ RAM lookups** (first read the Page Table entry from RAM, then read the actual data from RAM)—cutting memory speed by 50% (or **80% slower** with a 4-level page table!).

The **TLB (Translation Lookaside Buffer)** fixes this by keeping recent `VPN → PFN` mappings right inside the CPU's MMU:

```text
CPU generates Virtual Address (VPN + Offset)
        |
        v
  [ Check TLB ]  (Hardware parallel lookup: ~1 cycle)
    /       \
   / HIT     \ MISS
  v           v
Get PFN     Walk Page Table in RAM (slow: 100+ cycles)
instantly     |
  |           +--> Present bit == 0? --> [ PAGE FAULT ] (OS handles it)
  |           +--> Present bit == 1? --> Store (VPN -> PFN) in TLB
  |                                          |
  +--------------------+---------------------+
                       v
         Access Physical RAM (PFN + Offset)
```

### Effective Access Time (EAT) — Common Interview Calculation!
Suppose:
- TLB lookup time = **10 ns** (or ~1 cycle)
- RAM access time = **100 ns**
- TLB Hit Rate = **90%** (Miss Rate = **10%**)

For a 1-level page table:
- **On TLB Hit (90%):** `10 ns (TLB) + 100 ns (Data in RAM) = 110 ns`
- **On TLB Miss (10%):** `10 ns (TLB) + 100 ns (Page Table in RAM) + 100 ns (Data in RAM) = 210 ns`
- **EAT** = `0.90 × 110 + 0.10 × 210 = 99 + 21 = 120 ns` (Real CPUs achieve **99%+** TLB hit rates!).

---

## 6. Most Asked Interview Questions & Answers

### Q1. How does Paging eliminate External Fragmentation?
**Interview Answer:**
Because every virtual page and physical frame have the exact same fixed size (e.g., 4 KB), any available physical frame in RAM can be assigned to any virtual page. A process doesn't need one giant contiguous block of physical RAM, so scattered free frames are always usable.

### Q2. Why do modern 64-bit OSes use Multi-Level Page Tables instead of a single flat Page Table?
**Interview Answer:**
A single flat page table must reserve an entry for every possible virtual page in the entire address space—which for 64-bit addresses would require petabytes of RAM per process. A multi-level page table works like a sparse tree: the OS only allocates sub-tables for memory regions the process actually uses (stack, heap, code), saving huge amounts of RAM.

### Q3. What is the TLB, and what happens on a TLB Miss?
**Interview Answer:**
The TLB (Translation Lookaside Buffer) is a fast hardware cache inside the CPU's MMU storing recent `Virtual Page → Physical Frame` translations. On a **TLB Miss**, the hardware MMU (or OS) walks the Page Table in RAM to find the Physical Frame Number, inserts that mapping into the TLB for future accesses, and then fetches the actual data (or raises a Page Fault if the page isn't in RAM).

### Q4. What happens to the TLB during a Context Switch?
**Interview Answer:**
When switching between **different processes**, the active Page Table changes, so old `VPN → PFN` mappings in the TLB now point to the wrong process's memory. Either the TLB must be **flushed** (causing temporary TLB misses for the new process) or entries must be tagged with a **Process Context ID (PCID / ASID)** so multiple processes can safely coexist in the TLB. Switching *threads of the same process* keeps the same Page Table and does NOT invalidate the TLB!

### Q5. Why is the standard Page Size usually 4 KB (why not 64 bytes or 64 MB)?
**Interview Answer:**
It is a classic trade-off:
- **Too small (e.g., 64 bytes):** Page Tables become huge, TLB covers very little total memory (more TLB misses), and disk page-ins are inefficient.
- **Too large (e.g., 64 MB):** Wastes lots of RAM via **Internal Fragmentation** when small files/programs only need a few kilobytes.
4 KB balances small internal fragmentation with manageable page table size—though OSes also support **Huge Pages (2 MB / 1 GB)** for databases and JVM/ML workloads to drastically cut TLB misses!

### Q6. Explain the difference between the `Dirty` bit and the `Accessed` (Reference) bit in a Page Table Entry.
**Interview Answer:**
- **`Accessed` (Reference) bit:** Set to `1` by hardware whenever a page is read or written. The OS clears and checks it periodically to tell which pages are "hot" vs unused (needed for Clock / LRU page replacement).
- **`Dirty` (Modified) bit:** Set to `1` only when the page is **written to**. If a clean (`Dirty = 0`) page is evicted from RAM, the OS can discard it instantly because disk already has an exact copy; if `Dirty = 1`, the OS *must* write it back to disk/swap first!
