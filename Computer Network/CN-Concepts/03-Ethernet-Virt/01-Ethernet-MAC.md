[← Previous: Chapter 02.3 — Switching & WAN](../02-Topology/03-Switching-WAN.md) | [Next: 02 — Cables & Media →](./02-Cables-Media.md)

# Chapter 03.1 — Ethernet, MAC Addresses & Frame Format

## 1. What is Ethernet?

**Ethernet** (standardized as **IEEE 802.3**) is the dominant wired Local Area Network (LAN) technology in the world. Whenever you plug an RJ45 cable into a laptop, office wall jack, or data center server, you are using Ethernet at **Layer 1 & Layer 2**.

### Ethernet Speed Evolution (Know the Names!)

| Standard Name | IEEE Code | Speed | Cable Typically Used | Max Copper Distance |
| :--- | :--- | :--- | :--- | :--- |
| **Ethernet** | 802.3 | 10 Mbps | Coax / Cat3 (`10BASE-T`) | 100 m |
| **Fast Ethernet** | 802.3u | **100 Mbps** | Cat5 (`100BASE-TX`) | 100 m |
| **Gigabit Ethernet** | 802.3ab | **1 Gbps** | Cat5e / Cat6 (`1000BASE-T`) | 100 m |
| **10 Gigabit (10GbE)** | 802.3an | **10 Gbps** | Cat6a / Cat7 / Fiber | 100 m (Cat6a) / 55 m (Cat6) |
| **40GbE / 100GbE+** | 802.3ba/bj | **40–400 Gbps** | Fiber / Twinax DAC | Data Center Racks |

> **Naming Trick (`1000BASE-T`):** `1000` = Speed in Mbps (1000 Mbps = 1 Gbps), `BASE` = Baseband signal, `T` = Twisted-pair copper (`FX`/`SX`/`LX` = Fiber!).

---

## 2. What is a MAC Address?

Every network card (Ethernet NIC, Wi-Fi chip) comes with a **burned-in physical hardware address** called a **MAC (Media Access Control) Address**.

- **Length:** **48 bits = 6 Bytes** (written as 12 hexadecimal digits).
- **Format Examples:**
  - Colon style (Linux/Mac): `00:1A:2B:3C:4D:5E`
  - Hyphen style (Windows): `00-1A-2B-3C-4D-5E`
  - Dot style (Cisco): `001A.2B3C.4D5E`

### Structure of a MAC Address (Split in Half!)
```
  |<------ First 24 bits (3 Bytes) ------>|<------ Last 24 bits (3 Bytes) ------>|
  |             00 : 1A : 2B              |             3C : 4D : 5E             |
  |    OUI (Organizationally Unique ID)   |   NIC Specific (Vendor Assigned)     |
  |      Identifies Manufacturer          |      Unique Serial for that Card     |
  |       (e.g., Intel, Apple, Dell)      |                                      |
```

### Types of MAC Communication
1. **Unicast MAC:** Sent to **one specific device** (e.g., `00:1A:2B:3C:4D:5E`).
2. **Broadcast MAC:** Sent to **ALL devices in the local LAN**. Always **`FF:FF:FF:FF:FF:FF`** (all 48 bits are `1`s). Used by ARP and DHCP!
3. **Multicast MAC:** Sent to a **group** of subscribed devices (starts with `01:00:5E:...` for IPv4 multicast).

> **Interview Question:** Can a MAC address be changed?  
> **Answer:** Yes! While burned permanently into ROM (BIA — Burned-In Address), the OS can temporarily **spoof/override** the MAC address in software (which is why MAC filtering alone is NOT strong security).

---

## 3. The Ethernet Frame Format (IEEE 802.3)

At Layer 2, your IP Packet is wrapped inside an **Ethernet Frame**:

```
+----------+-----+----------+----------+-----------+--------------------+----------+
| Preamble | SFD | Dest MAC | Src MAC  | EtherType |   Payload (Data)   |   FCS    |
|  7 Bytes | 1 B |  6 Bytes | 6 Bytes  |  2 Bytes  |  46 - 1500 Bytes   | 4 Bytes  |
+----------+-----+----------+----------+-----------+--------------------+----------+
                  |<------------------- 64 to 1518 Bytes ------------------->|
                     (1522 Bytes if 4-Byte 802.1Q VLAN Tag is inserted!)
```

### Field-by-Field Explanation
1. **Preamble (7 bytes) + SFD (1 byte):** Alternating `10101010...` bits that wake up the receiver's clock, ending with Start Frame Delimiter (`10101011`) saying *"The frame starts right now!"*. *(Not counted in the 64–1518 byte frame size).*
2. **Destination MAC (6 bytes):** Who on the local LAN should receive this frame.
3. **Source MAC (6 bytes):** Who sent this frame (switches read this to learn which port you sit on!).
4. **EtherType (2 bytes):** Tells the receiver what Layer 3 protocol is inside:
   - `0x0800` = IPv4
   - `0x0806` = ARP
   - `0x86DD` = IPv6
   - `0x8100` = 802.1Q VLAN Tagged frame
5. **Payload / Data (46 to 1500 bytes):** Contains the Layer 3 IP Packet.
   - **MTU (Maximum Transmission Unit) = 1500 bytes**.
   - **Minimum Payload = 46 bytes:** If data is smaller (like a small ARP message), **padding zeros** are added so the total frame reaches at least **64 bytes** (required so collision detection works properly!).
6. **FCS — Frame Check Sequence (4 bytes):** Contains a **32-bit CRC** checksum. If even 1 bit flipped during transit, the receiver's CRC fails and the frame is **silently dropped**!

---

## 4. CSMA/CD vs Full-Duplex Switching

### Back in the Hub Days: Half-Duplex & CSMA/CD
When computers shared one wire via a **Hub**, two PCs talking at once caused a **collision** (corrupted electrical voltage). Ethernet solved this with **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)**:
1. **Carrier Sense:** Listen to the wire first. Is someone talking? Wait.
2. **Multiple Access:** If silent, start transmitting.
3. **Collision Detection:** Keep listening *while* sending. If a collision happens, send a **Jam Signal**, stop, and wait a **random Exponential Backoff** time before retrying.

### Modern Ethernet: Full-Duplex & Switches
Today, Hubs are dead—we use **Switches**. Every device gets its own dedicated point-to-point twisted pair wire (separate transmit and receive wires) running in **Full-Duplex**. Result: **Zero collisions**, and **CSMA/CD is disabled** on modern Gigabit+ switched links!

---

## 5. Collision Domain vs Broadcast Domain (Crucial Concept!)

- **Collision Domain:** A group of devices where, if two transmit at the same moment, their signals collide.
  - **Hub:** All ports share **1 Collision Domain**.
  - **Switch:** **Every port is its OWN separate Collision Domain!**
- **Broadcast Domain:** A group of devices that all receive a **Broadcast frame (`FF:FF:FF:FF:FF:FF`)** when one device sends it.
  - **Hub & Switch (default):** Do NOT block broadcasts → **All ports are in 1 Broadcast Domain**.
  - **Router (or VLANs):** **Stops Layer 2 broadcasts!** Each router port/VLAN is a separate Broadcast Domain.

---

## 6. What to Remember (Quick Revision)

- **Ethernet standard** = `IEEE 802.3`.
- **MAC Address** = `48 bits` (6 bytes hex): First 3 bytes = **OUI** (vendor), Last 3 bytes = **Device ID**. Broadcast = `FF:FF:FF:FF:FF:FF`.
- **Ethernet Frame:** Min **64 bytes**, Max **1518 bytes** (1522 with VLAN tag), **MTU = 1500 bytes**.
- **FCS (Trailer)** uses **CRC-32** to drop damaged frames (no retry at L2—TCP handles retries at L4!).
- **Switch** breaks **Collision Domains**; **Router/VLAN** breaks **Broadcast Domains**.

---

## 7. Corporate Interview Q&A

**Q1. Why is the minimum Ethernet frame size 64 bytes?**  
> **Answer:** Because of **CSMA/CD**. A sender must still be transmitting until the signal travels to the farthest end of the cable and a collision jam returns (round-trip propagation delay). At 10 Mbps and standard max segment length, that round trip equals **512 bits = 64 bytes**. Smaller frames are padded to 64 bytes.

**Q2. What happens when an Ethernet switch receives a frame with a corrupted FCS?**  
> **Answer:** The switch or NIC **silently drops** the corrupted frame. Layer 2 Ethernet only does *error detection*, not retransmission—higher layers like TCP (Layer 4) notice the missing segment and retransmit it.

---

[← Previous: Chapter 02.3 — Switching & WAN](../02-Topology/03-Switching-WAN.md) | [Next: 02 — Cables & Media →](./02-Cables-Media.md)
