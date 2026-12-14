[← Previous: Chapter 07.3 — Firewalls, Proxies & LBs](../07-Devices/03-Firewall-LB.md) | [Next: 02 — Routing Basics →](./02-Routing-Basics.md)

# Chapter 08.1 — Switching, VLANs, STP & LACP

## 1. How a Layer 2 Switch Actually Works

When you plug PCs into a managed Ethernet switch, the switch runs **4 core actions** on every frame:

1. **Learning:** Looks at the **Source MAC** of every incoming frame and writes `MAC Address → Port #` into its **MAC Address Table (CAM Table)** (entries age out after ~300 seconds if idle).
2. **Flooding:** If the **Destination MAC** is **unknown** (not in the table) OR is a **Broadcast (`FF:FF:FF:FF:FF:FF`)** / Multicast, the switch sends a copy out **all ports except the incoming port**.
3. **Forwarding:** If the Destination MAC *is* known on a different port, the switch sends it **strictly out that one port**.
4. **Filtering:** If Destination MAC sits on the *same* port it came from (e.g., behind a hub/AP), the switch drops it so traffic doesn't echo back.

### Switching Methods (How Fast Does It Forward?)
- **Store-and-Forward:** Waits for the **entire frame** to arrive, checks **FCS/CRC**, drops corrupted frames, then forwards. *(Safest, standard in modern switches).*
- **Cut-Through:** Reads only the first **6 bytes (Destination MAC)** and immediately starts forwarding before the rest of the frame even arrives! Ultra-low latency (used in high-frequency trading), *but* forwards corrupted frames too.
- **Fragment-Free:** Reads first **64 bytes** (skips tiny collision runts), then forwards.

---

## 2. VLANs (Virtual Local Area Networks)

### Why Do We Need VLANs?
Suppose HR, Engineering, and Guest Wi-Fi all sit in the same building plugged into the same physical switches. Without VLANs:
- Every ARP/DHCP broadcast hits **every laptop in the building**.
- Guests could scan HR servers directly on the same subnet!

**A VLAN logically slices ONE physical switch into multiple completely isolated virtual switches (separate Broadcast Domains / Subnets)!**

```
      [ Physical 24-Port Switch ]
      |-- Ports 1-8:   VLAN 10 (HR)       --> 192.168.10.0/24
      |-- Ports 9-16:  VLAN 20 (Dev)      --> 192.168.20.0/24
      |-- Ports 17-24: VLAN 30 (Guest)    --> 192.168.30.0/24
```
*Even though HR and Guest share the same physical metal box, a packet from VLAN 10 **cannot** reach VLAN 30 without passing through a Layer 3 Router/Firewall!*

### Access Port vs Trunk Port (`IEEE 802.1Q`)
- **Access Port:** Connects to **one end device** (PC, printer, camera). Carries traffic for **ONLY ONE VLAN** (frames are untagged when reaching the PC).
- **Trunk Port:** Connects **Switch-to-Switch** or **Switch-to-Router/Hypervisor**. Carries traffic for **MULTIPLE VLANs simultaneously** over one cable!
  - **How does the next switch know which VLAN a frame belongs to?** By inserting a **4-byte `802.1Q` Tag** right inside the Ethernet frame header containing a **12-bit VLAN ID (`1–4094` usable)**!
  - **Native VLAN:** The single VLAN (default `VLAN 1`—best practice is to change it!) sent **untagged** across a trunk link.

### Inter-VLAN Routing (Connecting VLAN 10 ↔ VLAN 20)
1. **Router-on-a-Stick:** One trunk cable connects Switch → Router; the router uses **sub-interfaces** (`g0/0.10`, `g0/0.20`) to route between VLANs. *(Simple, cheap, but single cable bottleneck).*
2. **Layer 3 Switch (SVI — Switch Virtual Interface):** The switch creates virtual internal L3 gateways (`vlan 10`, `vlan 20`) and routes between VLANs at **full hardware ASIC speed**! *(Corporate standard).*

---

## 3. STP — Spanning Tree Protocol (`IEEE 802.1D` & `RSTP 802.1w`)

### Why Layer 2 Loops Are Catastrophic!
In corporate offices, we always plug **two backup cables** between Switch A and Switch B so if Cable 1 breaks, Cable 2 saves us. **BUT Layer 2 Ethernet frames have NO TTL field!**

If PC1 sends a single ARP Broadcast (`FF:FF:FF:FF:FF:FF`) in a looped switch triangle:
- Switch A forwards to B and C → B forwards to C and A → C forwards to A and B...
- Within milliseconds, frames multiply exponentially → **Broadcast Storm** + **MAC Table Flapping** → **100% CPU & total network crash!**

### How STP Saves the Network
**STP** automatically detects redundant physical loops and **logically BLOCKS one backup port** so there is **only ONE loop-free active path**—while constantly watching via **BPDUs (Bridge Protocol Data Units)**! If the active cable gets cut, STP wakes up the blocked backup port automatically!

```
          [ Switch A (ROOT BRIDGE) ]
            /                    \
    (Forwarding)             (Forwarding)
          /                        \
    [ Switch B ] ---(BLOCKED!)--- [ Switch C ]   <-- Loop broken logically!
                   (Backup path)                     Wakes up if A-B or A-C fails!
```

### How STP Elects Roles (Memorize the Order!)
1. **Root Bridge Election:** All switches exchange BPDUs. The switch with the **LOWEST Bridge ID** (`Priority [default 32768] + MAC Address`) becomes the **Root Bridge** (king of the tree!).
2. **Root Port (RP):** Every non-root switch picks its **1 best/lowest-cost port** pointing toward the Root Bridge.
3. **Designated Port (DP):** Every link segment picks 1 forwarding port closest to the Root (all ports on the Root Bridge are Designated!).
4. **Blocked / Alternate Port:** Any remaining redundant port is **put into Blocking/Discarding state**—stops loops!

### Classic STP (802.1D) vs RSTP (802.1w)
- **Classic STP (802.1D):** Takes **30 to 50 seconds** to recover after a link breaks (too slow for modern voice/cloud!).
- **Rapid STP / RSTP (802.1w):** Converges in **1 to 2 seconds** (uses Discarding, Learning, Forwarding states).

---

## 4. Link Aggregation (`LACP — IEEE 802.3ad` / EtherChannel)

Suppose two switches are connected by two 1 Gbps cables. STP will **block one cable**, giving you only 1 Gbps!

**LACP (Link Aggregation Control Protocol)** bundles **2 to 8 physical cables** between two devices so STP sees them as **ONE single logical high-speed link**!
- **Benefits:**
  1. **More Bandwidth:** Four 1G links behave like a **4 Gbps bundle**.
  2. **Automatic Failover:** If 1 cable dies, traffic flows seamlessly across the remaining 3 without STP recalculation!
  3. **Load Balancing:** Spreads traffic flows across all bundled cables.
- *(Note: **MLAG / vPC** extends this across TWO separate physical switches for server dual-homing!)*

### Bonus: Port Mirroring (SPAN)
Copies live traffic from a switch port/VLAN to a monitoring port so **IDS** or **Wireshark** can inspect packets without interrupting real traffic.

---

## 5. What to Remember & Corporate Interview Q&A

- **VLANs** split 1 switch into multiple **Broadcast Domains**; `802.1Q` adds a **4-byte tag** (max `4,094` usable VLANs).
- **Access port** = 1 VLAN (to PC); **Trunk port** = Multiple VLANs (Switch ↔ Switch / Hypervisor).
- **STP** prevents **Broadcast Storms** (since L2 frames have **no TTL**); **Lowest Bridge ID** wins Root Bridge; **RSTP** recovers in ~1–2s.
- **LACP (`802.3ad`)** bundles multiple cables into 1 faster, redundant logical link.

**Q1. Why can a loop at Layer 2 bring down a network in seconds, whereas Layer 3 loops don't last forever?**  
> **Answer:** Layer 3 IP packets have a **TTL (Time to Live)** field that decrements at every router hop and gets dropped at `0`. Layer 2 Ethernet frames have **no TTL**—so without **STP**, broadcast frames spin forever around a switch loop, consuming 100% bandwidth and crashing switches (**Broadcast Storm**).

**Q2. Two switches are connected with 2 Ethernet cables for redundancy, and you want BOTH cables active at the same time giving double bandwidth. What do you configure?**  
> **Answer:** Configure **Link Aggregation / EtherChannel using LACP (`IEEE 802.3ad`)**. Without LACP, STP will block one of the two cables to prevent a loop; with LACP, both cables merge into one logical loop-free bundle.

---

[← Previous: Chapter 07.3 — Firewalls, Proxies & LBs](../07-Devices/03-Firewall-LB.md) | [Next: 02 — Routing Basics →](./02-Routing-Basics.md)
