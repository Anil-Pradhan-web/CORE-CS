[← Previous: 02 — Routing Basics](./02-Routing-Basics.md) | [Next: Chapter 09.1 — TCP Handshake & States →](../09-Transport/01-TCP-Handshake-State.md)

# Chapter 08.3 — Dynamic Routing Protocols (RIP, OSPF, EIGRP, BGP) & FHRP

## 1. Autonomous Systems: IGP vs EGP

The entire global Internet is divided into tens of thousands of independent organizations/ISPs (Jio, Airtel, Google, AWS, IITs). Each organization's network under one admin control is called an **Autonomous System (AS)** with a unique **ASN** (e.g., Google = `AS15169`, Cloudflare = `AS13335`).

- **IGP (Interior Gateway Protocol):** Routes packets **INSIDE** one company/AS.
  - Examples: **RIP, OSPF, IS-IS, EIGRP**.
- **EGP (Exterior Gateway Protocol):** Routes packets **BETWEEN DIFFERENT** ASes across the global Internet!
  - Only modern EGP in existence: **BGP (Border Gateway Protocol)**.

---

## 2. Distance-Vector Routing & RIP

### How Distance-Vector Works ("Routing by Rumor")
Each router ONLY knows about its **directly connected neighbors**—it doesn't see the whole map! Every 30 seconds, each router shares its entire routing table with neighbors (*"I can reach Network X in 2 hops"*). Uses the **Bellman-Ford Algorithm**.

### RIP (Routing Information Protocol)
- **Metric:** **Hop Count** (number of routers crossed). Ignores link speed! *(A 10 Mbps 1-hop link beats a 10 Gbps 2-hop link — terrible for modern networks!)*
- **Max Hop Limit:** **15 hops** (`16` = unreachable / infinity).
- **AD:** `120`.
- **The Count-to-Infinity Problem:** When a link breaks, two neighbor routers can keep telling each other *"I have a path via you"* and slowly increment hop count `3 → 4 → 5 ... → 16`!
  - **Fixes:** **Split Horizon** (never advertise a route back out the same interface you learned it from), **Route Poisoning** (immediately mark dead route as hop `16`), **Hold-Down Timers**.
- **RIPv1 vs RIPv2:** `v1` = Classful (no VLSM, uses broadcast). `v2` = Classless (supports CIDR/VLSM, uses multicast `224.0.0.9`).

---

## 3. Link-State Routing & OSPF *(Most Popular Enterprise IGP!)*

### How Link-State Works ("Full GPS Map")
Instead of rumors, **every router floods small updates (LSAs)** about its own local connections to **all routers** in the area. Every router builds an **identical complete topology map (LSDB)** of the whole network, then runs **Dijkstra's Shortest Path First (SPF)** algorithm independently!

### OSPF (Open Shortest Path First)
- **Type:** Open-standard Link-State IGP (runs directly over IP Protocol `#89`).
- **Metric:** **Cost** (based on **Bandwidth**: $\text{Cost} = \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}}$ — faster fiber links always beat slow links!).
- **AD:** `110`.
- **Convergence:** Very fast (seconds when a link drops); **loop-free**.
- **OSPF Areas (Hierarchy for Scaling):**
  - Splitting 500 routers into **Areas** keeps LSDBs small!
  - **Area 0 (Backbone Area):** Mandatory central hub—every other Area (`Area 1`, `Area 2`) **must connect to Area 0**!
- **Hello Packets:** Routers form neighbor adjacencies using `Hello` messages (multicast `224.0.0.5`) every 10s (Dead timer = 40s).

---

## 4. Hybrid / Advanced Distance-Vector: EIGRP

- **EIGRP (Enhanced Interior Gateway Routing Protocol):** Originally Cisco-proprietary (now partially open RFC 7868).
- **AD:** `90` (very trusted).
- **Algorithm:** **DUAL** (Diffusing Update Algorithm) — keeps a pre-calculated backup path (**Feasible Successor**) ready for **instant sub-second failover**!
- **Metric:** Composite calculation of **Bandwidth + Delay** (with optional Load/Reliability).

---

## 5. Path-Vector Routing & BGP *(The Glue of the Global Internet!)*

When Airtel talks to Google Cloud or AWS talks to Jio, they use **BGP (Border Gateway Protocol)**—the **only routing protocol running the global public Internet**!

- **Algorithm Type:** **Path-Vector** (prevents loops globally by storing the entire list of crossed AS numbers in the **`AS-PATH`** attribute—if a router sees its own AS number already in `AS-PATH`, it drops the route immediately!).
- **Transport:** Runs reliably over **TCP Port `179`** (unlike OSPF/RIP).
- **AD:** **`20`** for **eBGP** (between different companies/ASes) | **`200`** for **iBGP** (inside the same AS).
- **Speed vs Scale:** BGP is **intentionally slower** to react than OSPF, because it cares about **massive scale (950,000+ global IPv4 Internet routes)** and **Business Policy** (choosing paths by cost, contracts, `Local Preference`, `MED`, `AS-PATH` length—not just speed!).

---

## 6. Master Routing Protocol Comparison Table

| Protocol | Category | Algorithm | Metric | Max Scale / Hop | AD | Protocol / Port | Where Used |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **RIPv2** | Distance Vector (IGP) | Bellman-Ford | Hop Count | Max **15 hops** | 120 | UDP `520` | Legacy / tiny labs |
| **OSPF** | **Link-State** (IGP) | **Dijkstra (SPF)** | **Cost (Bandwidth)** | Multi-area (Area 0) | **110** | IP Proto `89` | **Most Enterprise LANs / DCs** |
| **EIGRP** | Advanced DV (IGP) | DUAL | Bandwidth + Delay | 255 hops (100 default) | **90** | IP Proto `88` | Cisco Enterprises |
| **IS-IS** | Link-State (IGP) | Dijkstra (SPF) | Cost | Massive ISP Cores | 115 | Layer 2 CLNS | Telecom / ISP Backbones |
| **BGP** | **Path-Vector** (EGP) | Path Attributes | Policy / AS-PATH | **Global Internet** | **20** (eBGP) | **TCP `179`** | **Internet / Cloud / Multi-ISP** |

---

## 7. FHRP (First-Hop Redundancy Protocols: HSRP, VRRP, GLBP)

Suppose you have **two edge routers** (`R1` and `R2`) for redundancy, *but* a PC can only have **ONE Default Gateway IP**! If `R1` (`192.168.1.1`) dies, the PC goes offline even though `R2` (`192.168.1.2`) is alive!

**Solution — FHRP!**
`R1` and `R2` share a **Virtual IP (`192.168.1.254`) and Virtual MAC**! All PCs use `192.168.1.254` as their Default Gateway. If `R1` (Active) crashes, `R2` (Standby) seamlessly takes over `192.168.1.254` in 1–3 seconds—PCs never even know!
- **HSRP:** Cisco proprietary (Active / Standby).
- **VRRP:** **Open industry standard** (Master / Backup — works across Cisco, Juniper, Linux!).
- **GLBP:** Cisco proprietary — **active/active load balancing** across multiple gateway routers simultaneously!

---

## 8. What to Remember & Corporate Interview Q&A

- **IGP = Inside AS** (`OSPF`, `RIP`, `EIGRP`); **EGP = Between ASes** (`BGP`).
- **RIP** = Hop count (max 15), slow, Count-to-Infinity.
- **OSPF** = Link-State (**Dijkstra**), Bandwidth cost, Area 0 backbone, AD 110.
- **BGP** = Path-Vector (**AS-PATH**), TCP **179**, runs the Internet & AWS Direct Connect, AD 20 (eBGP).
- **VRRP/HSRP** = Virtual Default Gateway failover.

**Q1. Why does the Internet use BGP instead of OSPF?**  
> **Answer:** OSPF floods every link change to all routers and runs Dijkstra on a full graph—if used across 70,000+ ISPs and nearly a million prefixes globally, routers would crash from constant SPF recalculations! Moreover, OSPF ignores business contracts. **BGP** scales effortlessly to millions of routes and lets ISPs apply **policy-based routing** (choosing routes based on cost/peering agreements via `AS-PATH` and `Local Preference`).

**Q2. How do Distance-Vector and Link-State protocols avoid routing loops differently?**  
> **Answer:** **Distance-Vector (RIP)** relies on **Split Horizon, Route Poisoning, and Hold-down timers** (still vulnerable to transient loops/Count-to-Infinity). **Link-State (OSPF)** gives every router the exact same complete topology graph and runs **Dijkstra**, which creates a loop-free shortest-path tree naturally.

---

[← Previous: 02 — Routing Basics](./02-Routing-Basics.md) | [Next: Chapter 09.1 — TCP Handshake & States →](../09-Transport/01-TCP-Handshake-State.md)
