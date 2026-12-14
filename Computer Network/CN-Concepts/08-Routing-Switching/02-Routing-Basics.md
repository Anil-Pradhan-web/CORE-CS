[← Previous: 01 — VLAN, STP & LACP](./01-VLAN-STP-LACP.md) | [Next: 03 — OSPF, RIP, BGP & FHRP →](./03-OSPF-RIP-BGP.md)

# Chapter 08.2 — Routing Tables, Static Routing & Longest Prefix Match

## 1. What is Routing?

If **Switching** delivers frames inside a single local neighborhood (Layer 2), **Routing** chooses the best highway path across **different networks worldwide** (Layer 3).

Every Router keeps a **Routing Table** (a GPS map of destinations). You can view yours right now on Windows/Linux using `route print` or `ip route`!

---

## 2. Anatomy of a Routing Table

Look at a typical routing table entry:

| Source (`Code`) | Destination Network | Next Hop (Gateway IP) | Outgoing Interface | Admin Distance (`AD`) | Metric |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **`C`** (Connected) | `192.168.1.0/24` | Directly connected | `eth0` | **0** | 0 |
| **`S`** (Static) | `10.50.0.0/16` | `172.16.0.2` | `eth1` | **1** | 0 |
| **`O`** (OSPF) | `10.20.0.0/16` | `172.16.0.6` | `eth2` | **110** | 20 |
| **`S*`** (Default Route) | **`0.0.0.0/0`** | `203.0.113.1` | `wan0` | **1** | 0 |

### 3 Key Terms You MUST Understand
1. **Administrative Distance (AD — Trustworthiness):**
   - Suppose a router learns the *same* network from BOTH OSPF and RIP. Which protocol does it trust? **Lower AD wins!**
   - *(Memorize standard Cisco AD table below!)*
2. **Metric (Best Path Within ONE Protocol):**
   - If OSPF knows **two different paths** to `10.20.0.0/16`, it picks the path with the **lowest Metric** (RIP measures *hop count*; OSPF measures *bandwidth cost*).
3. **Default Route (`0.0.0.0/0` in IPv4, `::/0` in IPv6):**
   - Known as the **Gateway of Last Resort**—matches *any* unknown IP (like the whole public Internet) if no more specific route exists!

### Standard Administrative Distance (AD) Table (Memorize!)

| Route Source | Administrative Distance (Lower = More Trusted) |
| :--- | :---: |
| **Directly Connected** | **`0`** |
| **Static Route** | **`1`** |
| **External BGP (eBGP)** | **`20`** |
| **EIGRP (Internal)** | **`90`** |
| **OSPF** | **`110`** |
| **IS-IS** | **`115`** |
| **RIP** | **`120`** |
| **Internal BGP (iBGP)** | **`200`** |

---

## 3. THE #1 ROUTING RULE: Longest Prefix Match!

Suppose a router has **3 routes** in its table for a packet going to **`192.168.10.25`**:
- Route A: `0.0.0.0/0` (Default route — matches 0 bits)
- Route B: `192.168.0.0/16` (Matches first 16 bits)
- Route C: `192.168.10.0/24` (Matches first 24 bits)
- Route D: `192.168.10.0/26` (Matches first 26 bits!)

Even if Route B was a Static Route (`AD = 1`) and Route D was learned via OSPF (`AD = 110`), **which route does the router pick?**

**Route D (`192.168.10.0/26`)!**

### Golden Decision Hierarchy of a Router:
1. **First Check — Longest Prefix Match (Most Specific `/CIDR`):** Always beats AD and Metric! (`/32` beats `/26`, `/26` beats `/24`, `/24` beats `/16`, `/0` is always last resort).
2. **Second Check (Only if exact same `/CIDR` prefix) — Lowest Administrative Distance (AD).**
3. **Third Check (Same prefix & same protocol) — Lowest Metric.** *(If equal metric too, router does **ECMP load balancing** across both paths!)*

---

## 4. Static Routing vs Dynamic Routing

### Static Routing
The network engineer **manually types** the routes into each router (`ip route 10.2.0.0 255.255.0.0 192.168.1.2`).
- **Pros:** Zero CPU/bandwidth overhead (no protocol chatter), predictable path, secure (can't be spoofed by rogue routing updates).
- **Cons:** **Does NOT adapt automatically** if a cable gets cut! Terrible to maintain on 100+ routers.
- **Best for:** Small branch offices, stub networks, **Default Routes (`0.0.0.0/0`)**.

### Dynamic Routing
Routers automatically talk to neighbor routers using protocols (**OSPF, RIP, EIGRP, BGP**), discover all networks, and **automatically re-route in seconds if a link goes down!**
- **Pros:** Scales to huge networks, **self-healing failover**, minimal manual typing.
- **Cons:** Uses slightly more router CPU, RAM, and link bandwidth; requires careful security/authentication.

---

## 5. What to Remember & Corporate Interview Q&A

- **Longest Prefix Match ALWAYS comes first** (most specific `/prefix` wins, even over AD!).
- **AD order:** Connected (`0`) < Static (`1`) < eBGP (`20`) < EIGRP (`90`) < OSPF (`110`) < RIP (`120`).
- **Default Route (`0.0.0.0/0`)** = catches everything else (lowest priority `/0`).

**Q1. A router has `10.1.0.0/16` via Static Route (AD=1) and `10.1.5.0/24` via OSPF (AD=110). A packet arrives for `10.1.5.10`. Which route does the router take?**  
> **Answer:** It takes the **OSPF route (`10.1.5.0/24`)**! Even though Static has a lower AD (`1` vs `110`), AD only compares **identical prefixes**. Routers ALWAYS apply **Longest Prefix Match** first, and `/24` is more specific than `/16`.

**Q2. What happens if a packet arrives at a router, matches NO entry in the routing table, and there is no Default Route (`0.0.0.0/0`)?**  
> **Answer:** The router **drops the packet** and usually sends an **`ICMP Destination Network Unreachable`** message back to the sender.

---

[← Previous: 01 — VLAN, STP & LACP](./01-VLAN-STP-LACP.md) | [Next: 03 — OSPF, RIP, BGP & FHRP →](./03-OSPF-RIP-BGP.md)
