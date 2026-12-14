[← Previous: 01 — IPv4 Basics](./01-IPv4-Basics.md) | [Next: 03 — IPv6 →](./03-IPv6.md)

# Chapter 04.2 — Subnetting, CIDR, VLSM & NAT/PAT

## 1. What is Subnetting and Why Do We Do It?

Suppose your company gets `192.168.1.0/24` (254 IPs), and you have 3 departments: **HR (30 PCs)**, **Dev (100 PCs)**, and **Guest Wi-Fi (50 devices)**.

If everyone stays in one flat network:
- One broadcast (`FF:FF:FF:FF:FF:FF`) hits **all 180 devices** (slow!).
- Guests can see HR/Dev devices directly (terrible security!).

**Subnetting** means **slicing one big network into smaller sub-networks (Subnets)** by borrowing bits from the **Host part** and giving them to the **Network part**.

---

## 2. CIDR Notation & Subnet Mask

**CIDR (Classless Inter-Domain Routing)** replaced rigid Class A/B/C boundaries. Instead of guessing classes, we explicitly specify how many bits are the Network ID using `/prefix`.

- **Example:** `192.168.10.25/24`
  - **`/24`** means: First **24 bits** = Network ID, remaining $32 - 24 = \mathbf{8\text{ bits}}$ = Host ID.
  - Binary Subnet Mask: `11111111.11111111.11111111.00000000` = **`255.255.255.0`**

### The 2 Golden Formulas (Memorize These!)
Let:
- $n$ = Number of **borrowed network bits** (extra `1`s added to the mask)
- $h$ = Number of **remaining host bits** (`0`s in the mask = `32 - CIDR`)

1. **Number of Subnets created** = $2^n$
2. **Usable Host IPs per Subnet** = $2^h - 2$
   *(Why `- 2`? Because **1st IP** = **Network Address** and **Last IP** = **Broadcast Address** — neither can be given to a PC!)*

---

## 3. Master `/24` to `/32` Cheat Sheet (Print This in Your Brain!)

| CIDR | Subnet Mask | Host Bits ($h$) | Block Size (`256 - last octet`) | Total IPs ($2^h$) | Usable Hosts ($2^h - 2$) | Common Use |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **`/24`** | `255.255.255.0` | 8 | 256 | 256 | **254** | Standard office LAN / Home Wi-Fi |
| **`/25`** | `255.255.255.128` | 7 | 128 | 128 | **126** | Split a `/24` into 2 halves |
| **`/26`** | `255.255.255.192` | 6 | 64 | 64 | **62** | Medium department (~50–60 hosts) |
| **`/27`** | `255.255.255.224` | 5 | 32 | 32 | **30** | Small team (~25 hosts) |
| **`/28`** | `255.255.255.240` | 4 | 16 | 16 | **14** | Tiny subnet / Cloud VPC subnet |
| **`/29`** | `255.255.255.248` | 3 | 8 | 8 | **6** | Small server cluster |
| **`/30`** | `255.255.255.252` | 2 | 4 | 4 | **2** | **Point-to-Point Router-to-Router link!** |
| **`/31`** | `255.255.255.254` | 1 | 2 | 2 | **2** *(RFC 3021)* | Special P2P link (no broadcast needed) |
| **`/32`** | `255.255.255.255` | 0 | 1 | 1 | **1** (Host route) | Exact single host IP (Firewalls / Loopback) |

---

## 4. How to Solve ANY Subnetting Question in 30 Seconds (Magic Block Method)

### Question: Given `192.168.10.75/26`, find Network ID, Broadcast ID, First & Last Usable IP.

**Step 1: Find Subnet Mask & Block Size**
- `/26` = `24` + **`2`** extra bits in the 4th octet.
- Binary of `2` ones: `11000000` = `128 + 64 = 192` → Mask = `255.255.255.192`.
- **Magic Block Size** = `256 - 192 = 64` *(or simply $2^{32-26} = 2^6 = 64$)*.

**Step 2: List Subnets Jumping by Block Size (`64`)**
- Subnet 1: `192.168.10.0`   – `192.168.10.63`
- Subnet 2: `192.168.10.64`  – `192.168.10.127`  ← **`75` falls here!**
- Subnet 3: `192.168.10.128` – `192.168.10.191`
- Subnet 4: `192.168.10.192` – `192.168.10.255`

**Step 3: Read the Answer Directly!**
- **Network Address:** `192.168.10.64`
- **First Usable IP:** `192.168.10.65`
- **Last Usable IP:** `192.168.10.126`
- **Broadcast Address:** `192.168.10.127`
- **Total Usable Hosts:** $64 - 2 = \mathbf{62}$

### Example 2 (Harder — `/20` in the 3rd Octet!): `172.16.37.10/20`
- `/20` is between `/16` and `/24`, so the interesting octet is the **3rd octet**!
- Extra bits in 3rd octet = `20 - 16 = 4` bits → `11110000` = `240`. Mask = `255.255.240.0`.
- **Block Size in 3rd octet** = `256 - 240 = 16`.
- Multiples of 16: `0, 16, 32, 48...` → `37` lies between `32` and `47`!
- **Network Address:** `172.16.32.0`
- **Broadcast Address:** `172.16.47.255`
- **Usable Range:** `172.16.32.1` to `172.16.47.254` ($2^{12} - 2 = 4,094$ hosts).

---

## 5. VLSM & Supernetting (Route Summarization)

### A. VLSM (Variable Length Subnet Masking)
Instead of giving every department equal `/26` chunks (and wasting IPs on a 2-router link!), **VLSM** lets you carve **different-sized subnets from the same block**—always assigning the **largest requirement first**:
- Dev (100 hosts) → `/25` (126 usable)
- Guest (50 hosts) → `/26` (62 usable)
- HR (25 hosts) → `/27` (30 usable)
- Router Link (2 hosts) → `/30` (2 usable)

### B. Supernetting / Route Summarization (CIDR Aggregation)
The **reverse of subnetting**! Combining multiple small networks into **one summary route** to keep Internet BGP routing tables small.
- Example: Combine `192.168.0.0/24`, `192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24` → All 4 share the first 22 bits → **`192.168.0.0/22`**.

---

## 6. NAT & PAT (How Billions of Devices Share Limited IPv4!)

Because there are 20+ billion devices but only ~4.3 billion IPv4 addresses, every home and office uses **Private IPs inside** and **NAT (Network Address Translation)** on the edge router to go out to the Internet.

```
  INTERNAL LAN (Private IPs)           ROUTER (NAT/PAT)             INTERNET (Public IP)
  Laptop A: 192.168.1.10:50001  ---\                             /--> Talks to Google
                                    [ Translates to 203.0.113.5 ]
  Phone  B: 192.168.1.11:50001  ---/   A -> :4001 | B -> :4002   \--> Talks to Netflix
```

### Three Types of NAT
1. **Static NAT (1-to-1):** One fixed Private IP permanently maps to one fixed Public IP (e.g., an internal company web server needing a constant public IP).
2. **Dynamic NAT (Many-to-Many Pool):** Private IPs grab temporary public IPs from a shared pool of public IPs.
3. **PAT — Port Address Translation / NAT Overload (Many-to-1):**
   - **What your home Wi-Fi & offices actually use!**
   - **Thousands of private devices share ONE single Public IP** by tracking unique **Source Port numbers** in a NAT Translation Table!

---

## 7. What to Remember & Corporate Interview Q&A

- **Usable Hosts Formula:** $2^{(32 - \text{CIDR})} - 2$ (except `/31` P2P and `/32` single host).
- **Point-to-Point router links** almost always use **`/30`** (or `/31`).
- **PAT (NAT Overload)** lets 100s of devices share **1 Public IP** using different Port Numbers.

**Q1. Why do we subtract 2 when calculating usable host IPs in a subnet?**  
> **Answer:** The **very first address** (all host bits `0`) is reserved as the **Network Identifier**, and the **very last address** (all host bits `1`) is reserved as the **Broadcast Address** for that subnet.

**Q2. You need to assign subnets to 50 devices. Which CIDR mask gives the best fit without wasting too many IPs?**  
> **Answer:** **`/26`** (`255.255.255.192`). A `/27` only gives 30 hosts (too small), while `/26` gives $2^6 - 2 = \mathbf{62}$ usable hosts.

**Q3. How does your home router know whether a returning packet from YouTube is for your laptop or your sibling's phone when both share the same public IP?**  
> **Answer:** Using **PAT (Port Address Translation)**. The router assigns a unique temporary public port in its NAT table for each outgoing connection (e.g., Laptop → Port `4001`, Phone → Port `4002`) and translates replies back to the exact private `IP:Port`.

---

[← Previous: 01 — IPv4 Basics](./01-IPv4-Basics.md) | [Next: 03 — IPv6 →](./03-IPv6.md)
