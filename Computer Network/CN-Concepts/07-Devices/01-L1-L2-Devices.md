[← Previous: Chapter 06.3 — Cloud & VPC](../06-DC-Cloud/03-Cloud-VPC.md) | [Next: 02 — L3 Devices & Gateways →](./02-L3-Gateways.md)

# Chapter 07.1 — Layer 1 & Layer 2 Networking Devices

Understanding which networking device operates at which OSI layer—and how it treats **Collision Domains** and **Broadcast Domains**—is a guaranteed question in CS exams and network interviews.

---

## 1. Layer 1 (Physical Layer) Devices — *"Dumb Signal Handlers"*

Layer 1 devices **do NOT read MAC addresses or IP addresses**. They only understand electrical voltages, light, or raw bits!

### 1. Repeater
- **Job:** Electrical/optical signals weaken over long cables (**attenuation**). A Repeater receives a weak signal, **cleans/regenerates it back to full strength**, and sends it onward (extending cable distance beyond 100 m).
- **Ports:** Usually **2 ports** (1 in, 1 out).
- **Domains:** **1 Collision Domain, 1 Broadcast Domain** (zero intelligence).

### 2. Hub (Multiport Repeater) — *Obsolete!*
- **Job:** Connects multiple computers physically in a **Star shape**, but electrically acts like a shared wire!
- **How it works:** When PC1 sends a frame to PC2, the Hub **blindly copies and floods those electrical bits out of EVERY other port** (PC2, PC3, PC4 all see it!).
- **Major Problems:**
  1. **Half-Duplex only** (only 1 PC can talk at a time → frequent **collisions**!).
  2. **Shared Bandwidth:** A 100 Mbps Hub splits 100 Mbps across *all* ports combined.
  3. **Zero Privacy:** PC3 can sniff PC1's traffic to PC2 easily.
- **Domains:** **All ports share 1 Collision Domain AND 1 Broadcast Domain.**

### 3. Modem (Modulator–Demodulator)
- **Job:** Converts **digital computer bits (`0/1`) ↔ analog signals** (and vice-versa) to travel over telephone lines (DSL) or cable TV coax networks.

### 4. Media Converter & Transceivers
- **Media Converter:** Simple L1 box converting **Copper RJ45 ↔ Fiber Optic** so a legacy copper switch can connect to a long-distance fiber link.
- **Patch Panel:** Passive cable organizer inside server racks (all wall jack cables terminate neatly on the back; short patch cords plug front ports into the Switch). *No power, pure L1 pass-through!*

---

## 2. Layer 2 (Data Link Layer) Devices — *"Smart MAC Handlers"*

Layer 2 devices understand **48-bit MAC addresses** and read Ethernet frames!

### 1. NIC (Network Interface Card)
- The physical Ethernet or Wi-Fi chip inside your laptop/server.
- Operates at **Layer 1 & Layer 2** (converts bits to electrical/radio signals AND holds your device's **Burned-In MAC Address** + checks FCS/CRC).

### 2. Bridge *(Ancestor of the Switch)*
- **Job:** Connects two LAN segments and reads **MAC addresses** in software to decide whether to **forward** a frame across to the other side or **filter (drop)** it if both sender and receiver are on the same segment.
- **Ports:** Typically **2 to 4 ports**; uses **CPU software** (slower than switches).
- **Domains:** Separates **Collision Domains** (1 per port), keeps **1 Broadcast Domain**.

### 3. Layer 2 Switch *(Backbone of Modern LANs!)*
Think of a Switch as a **super-fast hardware Bridge with 24 or 48 ports** using dedicated **ASIC chips** (forwarding at full wire speed)!

- **How it works:**
  1. Builds a **MAC Address Table (CAM Table)** mapping `MAC Address → Switch Port #` by inspecting the **Source MAC** of incoming frames.
  2. When PC1 sends a frame to PC2:
     - If PC2's MAC is in the table → **Unicast directly to ONLY PC2's port**! (PC3 & PC4 hear nothing!).
     - If unknown (or Broadcast `FF:FF:FF:FF:FF:FF`) → **Floods** out all ports except the incoming port.
- **Full-Duplex:** PC1 can send and receive simultaneously with **zero collisions**!
- **Domains:** **Each port = its OWN Collision Domain!** Still **1 Broadcast Domain** *(unless segmented with VLANs!)*.

#### Unmanaged vs Managed Switch (Important Corporate Distinction!)
| Feature | Unmanaged Switch | Managed Switch (Cisco, Aruba, Arista) |
| :--- | :--- | :--- |
| **Setup** | Plug-and-play (zero config) | CLI / Web GUI / SSH / API configurable |
| **Features** | Basic MAC forwarding only | **VLANs, STP, LACP, QoS, SNMP monitoring, Port Security** |
| **Where Used** | Small home setups, temporary desks | **Every corporate office & data center** |

### 4. Wireless Access Point (WAP / AP)
- **Job:** Acts like a **Layer 2 wireless bridge** connecting **Wi-Fi (802.11) devices** onto the **wired Ethernet LAN switch**!
- **Note:** An AP itself does NOT route IPs (your home "Wi-Fi router" is actually a **3-in-1 combo box**: Modem + Switch + Router + AP!). In corporate offices, dozens of ceiling APs connect via PoE to switches and are controlled by a central **WLC (Wireless LAN Controller)**.

---

## 3. Golden Domain Count Summary Table

Suppose a device has **$N$ active ports** (e.g., an 8-port device):

| Device | OSI Layer | Collision Domains | Broadcast Domains | Key Intelligence |
| :--- | :---: | :---: | :---: | :--- |
| **Repeater** | L1 | **1** | **1** | Regenerates weak signal |
| **Hub** (8 ports) | L1 | **1** | **1** | Dumb flood to every port |
| **Bridge** (2 ports) | L2 | **2** (1 per port) | **1** | Software MAC filtering |
| **Switch** (8 ports, no VLAN) | L2 | **8** (1 per port) | **1** | Hardware ASIC MAC table |
| **Router** (8 ports) | **L3** | **8** (1 per port) | **8** (1 per port!) | Stops L2 broadcasts, routes IPs |

---

## 4. What to Remember & Corporate Interview Q&A

- **Hub = L1, dumb, 1 Collision Domain, Half-Duplex.**
- **Switch = L2, MAC table, 1 Collision Domain per port, Full-Duplex, still 1 Broadcast Domain (unless VLANs).**
- **Access Point (AP) = L2 wireless bridge.**

**Q1. If I plug 10 PCs into a 10-port Hub vs a 10-port Switch, how many Collision Domains and Broadcast Domains exist in each?**  
> **Answer:**  
> - **10-port Hub:** **1** Collision Domain, **1** Broadcast Domain.  
> - **10-port Switch (no VLANs):** **10** Collision Domains (each port is isolated), **1** Broadcast Domain (ARP/DHCP broadcasts still hit all 10 PCs).

**Q2. Why do corporate networks buy expensive Managed Switches instead of cheap Unmanaged Switches?**  
> **Answer:** Managed switches support **VLANs** (isolating Guest/HR/Server traffic), **STP** (preventing network-crashing loops), **LACP** (combining links), **Port Security** (blocking rogue laptops), and **SNMP/Syslog** (monitoring outages).

---

[← Previous: Chapter 06.3 — Cloud & VPC](../06-DC-Cloud/03-Cloud-VPC.md) | [Next: 02 — L3 Devices & Gateways →](./02-L3-Gateways.md)
