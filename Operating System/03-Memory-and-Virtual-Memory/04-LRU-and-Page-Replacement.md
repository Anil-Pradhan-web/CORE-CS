# LRU Algorithm & Page Replacement

## 1. 30-Second Interview Answer
> *"When physical RAM is full and a page fault happens, the OS must pick a page to evict using a Page Replacement Algorithm. **LRU (Least Recently Used)** evicts the page that hasn't been accessed for the longest time—relying on temporal locality so hot pages stay in RAM. Because exact LRU is too slow to track on every CPU instruction, real OSes approximate it with the **Clock (Second-Chance)** algorithm, while applications implement exact O(1) LRU caches using a HashMap + Doubly Linked List."*

---

## 2. Why Page Replacement Exists (and Belady's Anomaly)

Suppose physical RAM has only **3 frames**, and a program accesses pages in order (`Reference String`):
`7, 0, 1, 2, 0, 3, 0, 4`

### Comparison of the 3 Classic Algorithms

| Algorithm | Rule (Who gets evicted?) | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **FIFO** | Oldest loaded page in RAM | Super simple queue | Can evict hot pages; suffers from **Belady's Anomaly** (more frames can cause *more* faults!) |
| **Optimal (OPT)** | Page not needed for longest time in the **future** | Minimum possible page faults (benchmark) | **Impossible in real life** (cannot predict the future) |
| **LRU** | Page unused for longest time in the **past** | Great real-world hit rate; **immune to Belady's Anomaly** | Expensive to maintain exact order in hardware on every memory read |

---

## 3. LRU Step-by-Step Trace (3 RAM Frames)

Reference string: **`7, 0, 1, 2, 0, 3, 0, 4`**

```text
Access | Frames in RAM (MRU -> LRU) | Status | Evicted
-------+----------------------------+--------+--------
  7    | [7]                        | FAULT  | -
  0    | [0, 7]                     | FAULT  | -
  1    | [1, 0, 7]                  | FAULT  | -
  2    | [2, 1, 0]                  | FAULT  | 7 (least recently used)
  0    | [0, 2, 1]                  | HIT    | - (0 moves to front / MRU!)
  3    | [3, 0, 2]                  | FAULT  | 1 (least recently used)
  0    | [0, 3, 2]                  | HIT    | - (0 moves to front / MRU!)
  4    | [4, 0, 3]                  | FAULT  | 2 (least recently used)

Total: 6 Page Faults, 2 Hits
```

Notice how at access `0` (5th step), `0` was already in RAM, so it jumped to **Most Recently Used (MRU)**—preventing `0` from being evicted when `3` arrived!

---

## 4. How Real OSes Approximate LRU: Clock (Second-Chance) Algorithm

A CPU executes **billions of memory reads per second**. Moving nodes in a linked list on every single read would crush performance!

So real OS kernels (Linux, Windows, BSD) approximate LRU using the Page Table's **`Accessed` (`R`) bit** and a circular pointer (**Clock Hand**):

```text
          [ Page A (R=1) ]
         /                \
[ Page D (R=0) ]      [ Page B (R=1) ]  <-- Clock Hand checks here:
         \                /                 - If R == 1: set R = 0 (Second Chance!) & move hand
          [ Page C (R=0) ]                  - If R == 0: EVICT this page!
```

1. Whenever hardware accesses a page, the MMU sets `R = 1` automatically (super fast!).
2. When RAM is full, the OS sweeps the clock hand:
   - If `R == 1` → the page was used recently! Give it a **second chance**: set `R = 0` and advance the clock hand.
   - If `R == 0` → nobody used it since the last sweep → **Evict this page!**
3. **Linux Enhancement:** Linux keeps **two lists**—an **`Active` list** (hot pages) and an **`Inactive` list** (eviction candidates)—acting as a 2-hand clock / Two-Queue LRU approximation!

---

## 5. Coding & System Design Tie-In: O(1) LRU Cache

In backend & coding interviews (e.g., LeetCode #146, Redis `allkeys-lru`), you are frequently asked: *"How do you implement an exact LRU Cache with **O(1)** `get(key)` and **O(1)** `put(key, value)`?"*

### Data Structure = `HashMap` + `Doubly Linked List`
- **HashMap (`dict`):** Maps `key → Node` for **O(1) lookup**.
- **Doubly Linked List:** Keeps nodes ordered from **MRU (Head)** to **LRU (Tail)** so moving a node to the front or deleting the tail takes **O(1)** pointer updates (singly linked list cannot delete an arbitrary middle node in O(1) without knowing its predecessor!).

```text
HashMap: { "a": NodeA, "b": NodeB, "c": NodeC }
                 |            |            |
                 v            v            v
HEAD (MRU) <-> [NodeC] <-> [NodeA] <-> [NodeB] <-> TAIL (LRU -> Evict first!)
```

### Clean Python Implementation (`OrderedDict` / Interview Note)
```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache: OrderedDict[int, int] = OrderedDict()  # Dict + Doubly Linked List in C

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)  # Mark as Most Recently Used: O(1)
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # Evict Least Recently Used (front): O(1)
```
*(In a coding interview, mention that Python's `OrderedDict` uses a HashMap + Doubly Linked List internally, and be ready to write the `Node(prev, next)` DLL class manually if the interviewer forbids `OrderedDict`!)*

---

## 6. Most Asked Interview Questions & Answers

### Q1. What is Belady's Anomaly, and does LRU suffer from it?
**Interview Answer:**
Belady's Anomaly is the surprising behavior in **FIFO** page replacement where giving a process **more** physical RAM frames can actually cause **more** page faults on certain access patterns. **LRU never suffers from Belady's Anomaly** because it satisfies the *stack property*: the set of pages kept in $k$ frames is always a subset of the pages kept in $k+1$ frames.

### Q2. Why don't OSes like Linux implement exact LRU for physical RAM pages?
**Interview Answer:**
Tracking exact recency requires updating a timestamp or moving a node in a list on *every single memory read/write*, which would destroy CPU pipeline/memory performance and cause massive lock contention across cores. Instead, kernels use the hardware **`Accessed` (`R`) bit** with the **Clock (Second-Chance) / Active-Inactive list** algorithm to approximate LRU cheaply.

### Q3. Why does an O(1) LRU Cache require a *Doubly* Linked List instead of a *Singly* Linked List?
**Interview Answer:**
When `get(key)` hits a node in the middle of the list, we look it up in the HashMap in O(1) and must unlink it and move it to the front. In a **Singly Linked List**, unlinking an arbitrary middle node requires finding its `prev` node (`O(N)` scan), whereas a **Doubly Linked List** stores `node.prev` so unlinking happens in **O(1)**.

### Q4. When does LRU perform poorly? (Scan Pollution Trap!)
**Interview Answer:**
Suppose a database runs a sequential full-table scan (reading 10 GB of cold rows once) on a machine with 4 GB RAM. Pure LRU evicts every single hot index/working-set page to make room for pages that will **never be accessed again**! That's why databases and Linux use variations like **2Q / LRU-K / Active-Inactive lists** so one-time sequential scans don't flush out genuinely hot pages.

### Q5. What happens when a dirty page is evicted by LRU?
**Interview Answer:**
If the page's `Dirty` bit is `0` (unmodified), the OS simply overwrites/frees the frame immediately. If the `Dirty` bit is `1` (modified in RAM), the OS must first flush those changes back to disk/swap before reusing the frame—which is why OSes prefer evicting clean pages or flushing dirty pages asynchronously in the background.
