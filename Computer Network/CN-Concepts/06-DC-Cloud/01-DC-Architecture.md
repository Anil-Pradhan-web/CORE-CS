[← Previous: Chapter 05.4 — Mail, File & NTP](../05-Protocols/04-Mail-File-NTP.md) | [Next: 02 — SAN, NAS, SDN & VXLAN →](./02-SAN-NAS-SDN.md)

# Chapter 06.1 — Data Centre Architecture (3-Tier vs Spine-Leaf)

## 1. What is a Data Centre?

A **Data Centre** is a specialized facility packed with thousands of servers, storage arrays, high-speed switches, redundant power generators, and cooling systems—where websites, banking apps, AI clusters, and cloud services actually run!

As a future corporate engineer (SDE, Cloud, DevOps, or Network), you will deploy applications inside data centers (AWS, Azure, GCP, or on-prem servers). Understanding **how traffic moves inside a Data Centre** is a huge interview edge!

---

## 2. North-South vs East-West Traffic (Crucial Concept!)

Before comparing architectures, know the two directions traffic flows inside a data center:

1. **North-South Traffic:** Data entering or leaving the Data Centre (between an **outside user** and a **server inside**).
   - *Example:* You open `amazon.in` from your phone.
2. **East-West Traffic:** Data moving **server-to-server INSIDE** the Data Centre!
   - *Example:* When you click "Buy Now", the Web Server talks to Auth Service, Inventory Microservice, Payment Service, Database, and Redis Cache—generating **80% of modern data center traffic**!

---

## 3. Traditional Three-Tier Architecture (Legacy Enterprise)

Designed in the 1990s–2000s when most traffic was **North-South**:

```
               [  Core Layer  ]  <-- High-speed L3 routing to Internet/WAN
                 /          \
        [Aggregation]    [Aggregation]  <-- Policy, VLAN routing, Firewalls
          /      \          /      \
     [Access]  [Access] [Access] [Access]  <-- Connects directly to Servers
       |  |      |  |     |  |     |  |
     [Servers] [Servers][Servers][Servers]
```

### The 3 Layers
1. **Access Layer:** Connects end servers or user PCs (Top-of-Rack switches).
2. **Aggregation / Distribution Layer:** Connects multiple access switches; handles VLAN routing, ACLs, and redundancy.
3. **Core Layer:** Ultra-fast backbone connecting Aggregation blocks to the WAN / Internet.

### Why Three-Tier Struggled in Modern Cloud & Microservices
- **STP Blocked Ports:** To stop Layer 2 loops, **Spanning Tree Protocol (STP)** shuts down half of the redundant links—wasting 50% of expensive bandwidth!
- **Poor East-West Latency:** A server in Rack A talking to Rack D might jump 4–5 hops up to Core and back down, creating unpredictable congestion and bottlenecks.

---

## 4. Modern Data Centre: Spine-Leaf Architecture (Clos Network)

Built specifically for **massive East-West traffic**, cloud apps, and AI clusters!

```
   SPINE LAYER (L3)     [ Spine 1 ]               [ Spine 2 ]
                         /  |  |  \               /  |  |  \
                        /   |  |   \             /   |  |   \
   LEAF LAYER (L2/L3) [L1] [L2] [L3] [L4]  <-- Every Leaf connects to EVERY Spine!
                       ||   ||   ||   ||
                     [Srv][Srv][Srv][Srv]
```

### Key Rules of Spine-Leaf
1. **Every Leaf switch connects directly to EVERY Spine switch** (a full-mesh bipartite graph!).
2. **Leaves NEVER connect to other Leaves**; **Spines NEVER connect to other Spines**.
3. **Servers, Storage, and Firewalls/WAN Routers** connect **only to Leaf switches** (not directly to Spines!).
4. **Uses Layer 3 Routing + ECMP (Equal-Cost Multi-Path)** instead of STP! All uplinks stay **100% active**—zero blocked ports!

### Why Companies Love Spine-Leaf
- **Predictable Low Latency:** Every server-to-server path is **exactly 2 hops** (`Leaf → Spine → Leaf`)—unless on the same leaf (`1 hop`)!
- **Easy Horizontal Scaling:** Need more bandwidth? Add another **Spine switch**. Need more servers? Add another **Leaf switch**.
- **No STP Bottleneck:** All links share traffic equally using ECMP.

### Three-Tier vs Spine-Leaf Comparison

| Feature | Three-Tier Architecture | Spine-Leaf Architecture |
| :--- | :--- | :--- |
| **Best Traffic Pattern** | North-South (Client ↔ Server) | **East-West** (Server ↔ Server / Microservices) |
| **Loop Prevention** | STP (blocks backup links!) | **Layer 3 ECMP** (all links active!) |
| **Latency** | Unpredictable (varies by hops) | **Fixed & Predictable** (max 2 switch hops) |
| **Scalability** | Vertical (buy bigger core switches) | **Horizontal** (add more spines/leaves) |
| **Where Used Today** | Campus offices (multi-floor buildings) | **AWS/Azure/GCP & Modern Data Centers** |

---

## 5. Rack Cabling & Physical Resiliency

### Rack Switch Placement
- **ToR (Top-of-Rack):** Each server rack has its own access/leaf switch sitting at the top of that rack. Short patch cables inside the rack, only 2–4 fiber uplinks leave the rack. *(Most popular in cloud DCs!)*
- **EoR (End-of-Row) / MoR (Middle-of-Row):** One giant switch chassis sits at the end/middle of an entire row of racks, and long cables run from every server to that row switch.

### Data Centre High Availability (HA) Essentials
- **NIC Teaming / Bonding + LACP:** Every server connects to **2 different Leaf switches** (using **MLAG / vPC**) so if one switch dies or reboots for updates, servers stay online with zero downtime!
- **Power Redundancy:** Dual power supplies (`A + B` feeds) + **UPS** batteries + **Diesel Generators** (`N+1` or `2N` redundancy).
- **Cooling (Hot Aisle / Cold Aisle):** Server racks face front-to-front (Cold Aisle gets AC air) and blow hot exhaust back-to-back (Hot Aisle sucks hot air out).

---

## 6. What to Remember & Corporate Interview Q&A

- **North-South** = Outside ↔ Inside. **East-West** = Server ↔ Server inside DC (~80% of modern traffic!).
- **Spine-Leaf:** Every Leaf connects to every Spine; uses **L3 ECMP** (no STP blocked ports); predictable **2-hop** max latency.
- **ToR** = Switch inside every rack (cleanest modern cabling).

**Q1. Why did modern cloud providers replace Three-Tier architecture with Spine-Leaf?**  
> **Answer:** Because modern microservices and distributed databases create massive **East-West (server-to-server)** traffic. Traditional 3-tier networks relied on **STP**, which wasted 50% of links and created bottlenecks at the Aggregation/Core layers. **Spine-Leaf** uses Layer 3 **ECMP** so every uplink stays active, scales horizontally, and guarantees predictable 2-hop latency between any two racks.

**Q2. In a Spine-Leaf network, can you plug two Leaf switches directly into each other or connect a server directly to a Spine?**  
> **Answer:** **No!** Connecting Leaf-to-Leaf or attaching servers directly to Spines breaks the symmetrical Clos design, causes asymmetric paths, and defeats predictable latency/ECMP load balancing. Servers/WAN routers always attach to **Leaf** switches (sometimes called Border Leaves for WAN/Firewall connections).

---

[← Previous: Chapter 05.4 — Mail, File & NTP](../05-Protocols/04-Mail-File-NTP.md) | [Next: 02 — SAN, NAS, SDN & VXLAN →](./02-SAN-NAS-SDN.md)
