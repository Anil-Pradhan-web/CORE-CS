[← Previous: 01 — Ethernet & MAC](./01-Ethernet-MAC.md) | [Next: 03 — Virtualization →](./03-Virtualization.md)

# Chapter 03.2 — Cables, Connectors & Physical Media

## 1. Copper vs Fiber Optics (Big Picture)

Physical media carries Layer 1 bits as **electrical signals (Copper)**, **light pulses (Fiber Optic)**, or **radio waves (Wireless)**.

| Feature | Copper (Twisted Pair) | Fiber Optic |
| :--- | :--- | :--- |
| **Signal Type** | Electrical voltage | Light pulses (LED / Laser) |
| **Max Distance (Ethernet)** | **100 meters** | **Hundreds of meters to 40+ km** |
| **EMI (Electrical Interference)** | Affected (motors, power lines) | **100% Immune** (no electricity!) |
| **Security (Tapping)** | Easier to tap/eavesdrop | Very hard to tap without detection |
| **Cost & Fragility** | Cheap, flexible, easy to crimp | Costlier transceivers, glass core fragile |

---

## 2. Twisted Pair Cables (UTP vs STP)

Inside an Ethernet cable are **8 color-coded copper wires twisted into 4 pairs**. Why twisted? Twisting cancels out **Electromagnetic Interference (EMI)** and **Crosstalk** (signals leaking from one wire to the neighboring wire).

- **UTP (Unshielded Twisted Pair):** Most common in offices/homes. Lighter, cheaper, flexible; no metal foil shield.
- **STP (Shielded Twisted Pair):** Has metallic foil/braid shielding around wires. Used in factories, server rooms, or near heavy power cables to block interference. (Must be properly grounded!).
- **Plenum vs Non-Plenum (PVC) Jacket:** *Important corporate/exam detail!* **Plenum-rated** cables use fire-retardant jackets that don't emit toxic smoke in air ducts/false ceilings; **PVC/Riser** cables are cheaper for normal walls.

### Copper Cable Categories (Know These Numbers!)

| Category | Max Speed | Max Distance | Bandwidth | Common Use |
| :--- | :--- | :--- | :--- | :--- |
| **Cat5** | 100 Mbps | 100 m | 100 MHz | Obsolete (old setups) |
| **Cat5e** | **1 Gbps** | 100 m | 100 MHz | Budget Gigabit homes/offices |
| **Cat6** | **1 Gbps** (100m) / **10 Gbps** (55m) | 100 m / 55 m | 250 MHz | Standard modern offices |
| **Cat6a** | **10 Gbps** | **100 m** | 500 MHz | Enterprise 10GbE & Wi-Fi AP uplinks |
| **Cat7 / Cat8** | 10–40 Gbps | 30 m (Cat8 = 40G) | 600–2000 MHz | Data Center short switch-to-server links |

---

## 3. Connectors & Pinouts (T568A vs T568B)

- **RJ45 (8P8C):** Standard 8-pin Ethernet connector.
- **RJ11:** Smaller 4/6-pin phone line connector (used for DSL/landlines).
- **Straight-Through Cable:** Both ends use the **same standard** (usually `T568B` on both sides). Used to connect *unlike* devices (PC ↔ Switch, Switch ↔ Router).
- **Crossover Cable:** One end `T568A`, other end `T568B` (swaps Transmit pins 1,2 with Receive pins 3,6). Used for *like* devices (PC ↔ PC, Switch ↔ Switch).
- **Auto-MDIX:** Modern Gigabit switches and laptops detect pin polarity automatically—so straight-through cables work everywhere today!

---

## 4. Coaxial Cable & Twinax

- **Coaxial Cable:** Central copper core + insulation + braided shield. Uses **BNC** or **F-type** connectors. Used today for **Cable Internet (DOCSIS)** and TV.
- **Twinax (DAC — Direct Attach Copper):** High-speed twin-copper cable with built-in SFP+/QSFP ends used inside Data Center racks for cheap, low-latency 10G/25G/100G connections (< 5–7 meters).

---

## 5. Fiber Optic Cables (Single-Mode vs Multi-Mode)

Fiber sends laser/LED light down ultra-pure glass strands using **total internal reflection**.

| Feature | Single-Mode Fiber (SMF) | Multi-Mode Fiber (MMF) |
| :--- | :--- | :--- |
| **Core Size** | Tiny (**8–10 microns**) | Larger (**50 or 62.5 microns**) |
| **Light Source** | **Laser** (single light beam) | **LED / VCSEL** (multiple bouncing rays) |
| **Jacket Color** | **Yellow** | **Orange** (OM1/OM2) or **Aqua/Lime** (OM3/OM4/OM5) |
| **Distance** | **Very Long (10 km – 80+ km)** | **Short–Medium (300 m – 550 m)** |
| **Cost** | Cheaper cable, **expensive optics** | Slightly thicker cable, **cheaper optics** |
| **Best Use** | Between cities, campuses, ISPs | Inside a building / Data Center racks |

### Common Fiber Connectors & Transceivers
- **LC (Lucent Connector):** Small square push-pull connector—*most popular in modern enterprise switches/SFPs*.
- **SC (Subscriber Connector):** Square push-pull, slightly larger.
- **ST (Straight Tip):** Round twist-lock (bayonet), older setups.
- **MPO/MTP:** Multi-fiber ribbon connector for 40G/100G/400G data centers.
- **Transceivers:** Modular hot-swappable optical adapters plugged into switches: **SFP** (1G), **SFP+** (10G), **QSFP+** (40G), **QSFP28** (100G).

---

## 6. Power over Ethernet (PoE)

**PoE** sends **both Data AND DC Electric Power** over a single Cat5e/Cat6 Ethernet cable! That's why ceiling Wi-Fi Access Points, CCTV IP Cameras, and VoIP desk phones don't need a nearby wall power socket.

| PoE Standard | Common Name | Max Power at Switch (PSE) | Typical Devices |
| :--- | :--- | :--- | :--- |
| **IEEE 802.3af** | **PoE** | **15.4 W** | VoIP phones, basic IP cameras, simple APs |
| **IEEE 802.3at** | **PoE+** | **30 W** | Wi-Fi 6 APs, PTZ (pan-tilt-zoom) cameras |
| **IEEE 802.3bt** | **PoE++ (Type 3/4)** | **60 W / 90–100 W** | Video conferencing units, thin clients, LED lights |

*(If your switch doesn't support PoE, you can put a **PoE Injector** mid-span on the cable!)*

---

## 7. What to Remember (Quick Revision)

- Copper Ethernet limit = **100 meters** (Cat6 does 10G only up to 55 m; **Cat6a** does 10G full 100 m).
- **Single-Mode (Yellow)** = Laser, tiny core, long distance (km). **Multi-Mode (Aqua/Orange)** = LED, wider core, inside buildings (< 550 m).
- **Plenum cable** = required in air-handling drop ceilings (low toxic smoke).
- **PoE:** `802.3af` (15.4W) < `802.3at` (30W) < `802.3bt` (60–100W).

---

## 8. Corporate Interview Q&A

**Q1. You need to connect two server buildings 2 km apart across a university campus. Which cable do you choose and why?**  
> **Answer:** **Single-Mode Fiber (SMF)**. Copper Ethernet stops at 100 m and Multi-Mode Fiber typically caps around 300–550 m at 10 Gbps, whereas Single-Mode Fiber easily runs 10+ km with minimal signal loss and zero electrical/lightning interference outdoors.

**Q2. What is the difference between Cat6 and Cat6a?**  
> **Answer:** Both can carry 10 Gbps, but **Cat6** supports 10 Gbps only up to **55 meters**, whereas **Cat6a (Augmented)** has stricter twisting/shielding (500 MHz) and supports 10 Gbps for the **full 100 meters**.

---

[← Previous: 01 — Ethernet & MAC](./01-Ethernet-MAC.md) | [Next: 03 — Virtualization →](./03-Virtualization.md)
