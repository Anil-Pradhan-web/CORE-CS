[← Previous: 02 — Topologies](./02-Topologies.md) | [Next: Chapter 03.1 — Ethernet & MAC →](../03-Ethernet-Virt/01-Ethernet-MAC.md)

# Chapter 02.3 — Transmission Modes, Switching & WAN Connections

## 1. Transmission Modes (Direction of Data Flow)

How can two connected devices talk to each other? Three possible modes:

| Mode | Direction | Real-Life Analogy | Network Example |
| :--- | :--- | :--- | :--- |
| **Simplex** | **One-way only** (A → B always) | TV broadcast, Radio, Keyboard → Monitor | Broadcast radio, IoT sensor sending telemetry |
| **Half-Duplex** | **Both ways, ONE at a time** | **Walkie-Talkie** ("Over!") | Old Ethernet Hubs (CSMA/CD), Classic Wi-Fi (802.11) |
| **Full-Duplex** | **Both ways SIMULTANEOUSLY** | **Phone Call** (both talk & listen together) | Modern Switched Ethernet (Cat6 with Switches) |

> **Important Note:** A **1 Gbps Full-Duplex** link can send 1 Gbps AND receive 1 Gbps simultaneously (2 Gbps aggregate capacity) with **zero collisions**!

---

## 2. Switching Techniques (How Networks Forward Data)

When data travels from Source A to Destination B across intermediate nodes, how does the network allocate paths?

### A. Circuit Switching *(Classic Telephone Style)*
- **How it works (3 Phases):**
  1. **Connection Setup:** A dedicated physical/reserved path is booked from A to B before any data moves.
  2. **Data Transfer:** All data flows continuously along that exact reserved circuit.
  3. **Teardown:** Path is released when finished.
- **Pros:** Guaranteed fixed bandwidth, zero packet reordering, predictable low jitter (great for raw voice).
- **Cons:** **Huge resource waste!** If both people stay silent on a phone call, nobody else can use that booked bandwidth. Setup delay before sending starts.
- **Example:** Traditional PSTN landline telephone network.

### B. Packet Switching *(How the Internet Works!)*
- **How it works:** Data is chopped into small chunks (**Packets**). Each packet has a header with Source & Destination IP and shares the links with packets from millions of other users.
- **Two Types of Packet Switching:**
  1. **Datagram Packet Switching (Connectionless):**
     - *Every packet is routed independently.* Packet 1 might take Path A, Packet 2 might take Path B! Packets can arrive **out of order** (TCP reorders them at the receiver).
     - **Example:** The Internet (**IP**).
  2. **Virtual Circuit Packet Switching (Connection-Oriented):**
     - A logical path (Virtual Circuit ID) is set up first; all packets follow that exact path in order, while still sharing link bandwidth dynamically with other flows.
     - **Examples:** Frame Relay, ATM, **MPLS** (Label Switching).

### Circuit Switching vs Packet Switching — Quick Table

| Feature | Circuit Switching | Packet Switching |
| :--- | :--- | :--- |
| **Dedicated Path?** | Yes (reserved for entire session) | No (shared dynamically on demand) |
| **Bandwidth Efficiency** | Low (idle time wasted) | **High** (statistical multiplexing) |
| **Setup Delay** | Yes (before sending data) | Minimal/None (for Datagram IP) |
| **Packets Out of Order?** | Never | Possible (in Datagram networks) |
| **Example** | Old landline PSTN calls | **The Internet (IP)** |

---

## 3. Connection-Oriented vs Connectionless Communication

- **Connection-Oriented:** Both sides establish state/agreement first before sending data, track delivery, and cleanly close afterward. *(Example: **TCP**, Phone call).*
- **Connectionless:** Sender just fires packets with the destination address immediately—no handshake, no guarantee. *(Example: **UDP**, IP, Sending a postcard).*

---

## 4. WAN & Internet Connection Technologies

How do homes and corporate offices connect to ISPs and the Internet?

### Home / Broadband Connections
1. **DSL (Digital Subscriber Line):** Uses old copper **telephone lines** (RJ11). Speeds drop as distance from the telephone exchange increases. Asymmetric (**ADSL**: download faster than upload).
2. **Cable Broadband:** Uses **coaxial TV cables** (DOCSIS). Shared bandwidth with neighbors in your street (can slow down at night).
3. **Fiber / FTTH (Fiber to the Home):** Uses **glass optical fiber** carrying light pulses. Fastest speeds (100 Mbps – 10 Gbps+), symmetrical upload/download, immune to electrical interference.

### Corporate / Enterprise WAN Connections
4. **Leased Line (Dedicated Circuit):** A private, dedicated, symmetrical fiber link between two office buildings (e.g., T1/E1 or Metro Ethernet). Very reliable and expensive; guaranteed SLA.
5. **MPLS (Multiprotocol Label Switching):** ISP uses short **labels** instead of full IP lookups to route enterprise traffic fast with **QoS** (prioritizing voice/video calls over normal downloads).
6. **Cellular (4G LTE / 5G):** Wireless WAN used for mobile users or as a **backup failover link** if an office's main fiber gets cut!
7. **Satellite (GEO vs LEO like Starlink):**
   - *GEO (High orbit, ~35,786 km):* High latency (~600 ms RTT), good for remote areas.
   - *LEO (Low Earth Orbit, ~550 km):* Much lower latency (~25–50 ms), fast broadband anywhere on Earth.
8. **SD-WAN (Software-Defined WAN):** Modern corporate trend! Instead of paying huge money for expensive MPLS circuits everywhere, companies bond cheap **Fiber + Broadband + 5G** together using software that intelligently picks the best path for Zoom, AWS, and internal apps automatically.

---

## 5. What to Remember (Quick Revision)

- **Simplex** = 1-way; **Half-Duplex** = 2-way one at a time (walkie-talkie); **Full-Duplex** = 2-way simultaneously (switches).
- **Packet Switching** wins on the Internet because sharing bandwidth statistically lets millions of users share links efficiently.
- **FTTH Fiber** = fastest residential/business broadband; **MPLS** = classic enterprise QoS WAN; **SD-WAN** = modern software-controlled multi-link WAN.

---

## 6. Corporate Interview Q&A

**Q1. Why does the Internet use Packet Switching instead of Circuit Switching?**  
> **Answer:** Web browsing and API calls are **bursty** (you load a webpage in 0.5 seconds, then read it for 2 minutes). Circuit switching would leave expensive fiber idle 95% of the time. Packet switching lets thousands of users share the exact same fiber dynamically, driving costs down and utilization up.

**Q2. What is the difference between MPLS and SD-WAN?**  
> **Answer:** **MPLS** relies on expensive private ISP circuits using label switching for predictable QoS. **SD-WAN** sits on top of *any* transport (cheaper broadband, LTE/5G, or MPLS), automatically encrypting traffic and routing apps dynamically based on real-time link health.

---

[← Previous: 02 — Topologies](./02-Topologies.md) | [Next: Chapter 03.1 — Ethernet & MAC →](../03-Ethernet-Virt/01-Ethernet-MAC.md)
