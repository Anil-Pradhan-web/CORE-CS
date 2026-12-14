[← Previous: 01 — Network Types](./01-Network-Types.md) | [Next: 03 — Switching & WAN →](./03-Switching-WAN.md)

# Chapter 02.2 — Physical & Logical Topologies

## 1. Physical vs Logical Topology (Very Common Interview Question!)

**Topology** simply means *the layout or map of how devices are connected*.

- **Physical Topology:** How the **cables and hardware are physically plugged in** (what you actually see when you look at the room/rack).
- **Logical Topology:** The actual **path data signals take** across the network.

> **Classic Example:** In modern Ethernet LANs with a **Hub**, devices are physically wired like a **Star** (all cables go to one center box), *but* logically the Hub broadcasts signals to every port like a **Bus**! So **Physical = Star**, **Logical = Bus**.

---

## 2. The 6 Classic Network Topologies

### 1. Bus Topology
All devices share **one single backbone cable** (with **terminators** at both ends to absorb signals and prevent bounce-back).

```
  Terminator ===[PC1]===[PC2]===[PC3]===[PC4]=== Terminator
                       (Backbone Cable)
```

- **Pros:** Very cheap; needs minimal cabling; easy to understand for tiny old networks.
- **Cons:** If the backbone cable breaks anywhere, the **entire network goes down**. Heavy traffic causes collisions; very hard to troubleshoot.
- **Where used today:** Practically obsolete for LANs (old coaxial Ethernet `10BASE2`), though bus concepts exist inside hardware circuit boards.

---

### 2. Star Topology *(Most Common LAN Topology Today!)*
Every device connects via its own individual cable to a **central device (Switch or Hub)**.

```
         [PC1]
           |
  [PC2]--[Switch]--[PC3]
           |
         [PC4]
```

- **Pros:**
  - If one device's cable breaks, **only that device disconnects**—everyone else keeps working.
  - Easy to add/remove devices and troubleshoot (`link light` on the switch port).
- **Cons:**
  - **Single Point of Failure (SPOF):** If the central switch dies (or loses power), every connected PC loses network access.
  - Uses more cable than Bus.
- **Where used today:** Almost **every home, college lab, and corporate office floor**.

---

### 3. Ring Topology
Each device connects to exactly **two neighbors**, forming a closed loop. Data travels in one direction (or two directions in a Dual Ring) from node to node.

```
     [PC1] -----> [PC2]
       ^            |
       |            v
     [PC4] <----- [PC3]
```

- **How media access works:** Often uses a **Token** (Token Ring / FDDI) — only the PC holding the electronic token can talk, preventing collisions.
- **Pros:** Fair access for every device; predictable performance under load.
- **Cons:** In a single ring, **one broken cable or dead PC breaks the whole ring**. Adding a new PC temporarily interrupts the network.
- **Where used today:** Legacy Token Ring LANs; **Fiber Rings (SONET/SDH & Metro ISP Rings)** use **Dual Rings** so traffic reverses direction automatically if one fiber gets cut!

---

### 4. Mesh Topology *(Highest Reliability)*
Devices are directly interconnected with multiple redundant paths.

```
   FULL MESH (4 nodes = 6 links)          PARTIAL MESH
     [A] ------- [B]                    [A] ------- [B]
      | \       / |                      | \         |
      |   \   /   |                      |   \       |
      |     X     |                      |     \     |
      |   /   \   |                      |       \   |
     [C] ------- [D]                    [C] ------- [D]
```

- **Full Mesh:** Every device connects directly to **every other device**.
  - **Exact Formula for Links:** $\text{Links} = \frac{n(n - 1)}{2}$
  - **Ports required per device:** $n - 1$
  - *Example:* For `6` routers in Full Mesh: $\frac{6 \times 5}{2} = 15$ cables, and each router needs `5` ports!
- **Partial Mesh:** Only critical nodes (e.g., Headquarters and main Data Centers) get redundant direct links; branch offices connect to 1 or 2 hubs.
- **Pros:** **Zero single point of failure**; massive fault tolerance and dedicated bandwidth.
- **Cons:** Extremely expensive and cabling explodes quadratically ($O(n^2)$) as nodes grow.
- **Where used today:** **WAN backbones, ISP core routers, Spine-Leaf Data Centers, and Wireless Mesh (Wi-Fi Mesh)**.

---

### 5. Tree (Hierarchical) Topology
Combines multiple **Star topologies** connected together in a parent-child hierarchy (like an upside-down tree).

```
           [Core Switch]
           /           \
    [Switch A]       [Switch B]
     /      \         /      \
  [PC1]    [PC2]   [PC3]    [PC4]
```

- **Pros:** Scales cleanly across multi-floor corporate buildings (Campus/Enterprise 3-tier design); easy fault isolation per branch.
- **Cons:** If the root/core switch fails, the branches cannot reach each other; heavy cabling toward the root.

---

### 6. Hybrid Topology
A real-world mix of **two or more topologies** (e.g., a Star-Mesh or Star-Ring network).
- **Example:** Corporate offices use **Star** on every floor, connected to a **Mesh** of core routers across cities. Almost every large real-world enterprise is a Hybrid topology!

---

## 3. Master Comparison & Formula Cheat Sheet

| Topology | Cable Formula (approx) | Reliability | Cost | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Bus** | 1 main cable | Very Low (backbone cut = total crash) | Lowest | Legacy / educational |
| **Star** | $n$ cables (to switch) | Medium-High (1 PC cut = fine; Switch = SPOF) | Medium | Office LANs, Homes |
| **Ring** | $n$ cables | Low (Single ring) / High (Dual ring) | Medium | Metro ISP Fiber Rings |
| **Full Mesh** | $\frac{n(n-1)}{2}$ cables | **Highest** (multiple backups) | Highest | WAN Cores, Data Centers |
| **Partial Mesh** | Between Star & Full Mesh | High (balanced redundancy) | High | Enterprise WAN branches |
| **Tree / Hybrid** | Mixed | Medium–High | Medium–High | Large Campuses & Enterprises |

---

## 4. What to Remember & Memory Tricks

- **Full Mesh Formula:** Always test with $n=4$: $\frac{4 \times 3}{2} = 6$ links (a square with 2 diagonals = 6 lines!).
- **Star SPOF:** Central Switch is the Single Point of Failure.
- **Real World:** LANs = **Star**; WAN Cores = **Mesh**; Enterprise overall = **Hybrid**.

---

## 5. Corporate Interview Q&A

**Q1. If a company has 10 routers and wants a Full Mesh topology, how many cables and ports per router are needed?**  
> **Answer:** Total cables = $\frac{10 \times 9}{2} = \mathbf{45}$ cables. Each router needs $10 - 1 = \mathbf{9}$ interfaces/ports. That is why enterprises use **Partial Mesh** instead of Full Mesh when connecting 50+ branches!

**Q2. How can a network be Star physically and Bus logically?**  
> **Answer:** When PCs are plugged into an Ethernet **Hub** in a star shape, the Hub simply copies incoming electrical signals to every other port—behaving logically like a shared Bus cable with collisions.

---

[← Previous: 01 — Network Types](./01-Network-Types.md) | [Next: 03 — Switching & WAN →](./03-Switching-WAN.md)
