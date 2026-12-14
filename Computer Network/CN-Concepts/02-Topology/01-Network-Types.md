[← Previous: Chapter 01.3 — Encapsulation](../01-OSI-TCPIP/03-Encapsulation.md) | [Next: 02 — Topologies →](./02-Topologies.md)

# Chapter 02.1 — Network Types & Architectures

## 1. What is a Computer Network?

A **computer network** is simply two or more computing devices (laptops, servers, phones, routers, IoT sensors) connected via cables or wireless links to **share data, applications, and hardware resources** (like printers or storage).

Networks are mainly categorized by:
1. **Geographical Size** (PAN, LAN, CAN, MAN, WAN)
2. **Purpose / Media** (WLAN, SAN, VPN)
3. **Architecture / Control** (Client-Server vs Peer-to-Peer)

---

## 2. Network Types by Size (Smallest to Largest)

```
PAN (~10m)  <  LAN (Building)  <  CAN (Campus)  <  MAN (City)  <  WAN (Global)
[Earbuds]      [Office/Home]     [College/IT Park]  [Metro Fiber]  [The Internet]
```

### 1. PAN (Personal Area Network)
- **Range:** Around **1 to 10 meters** (within one person's reach).
- **Examples:** Phone connected to Bluetooth earbuds, smartwatch, wireless keyboard/mouse, USB tethering.
- **Tech:** Bluetooth, Zigbee, NFC, USB.

### 2. LAN (Local Area Network)
- **Range:** A single room, home, office floor, or small building (**up to a few hundred meters**).
- **Features:** High speed (100 Mbps to 10+ Gbps), low latency, privately owned and managed by one person or company.
- **Tech:** Ethernet (RJ45 cables), Switches, Wi-Fi.

### 3. WLAN (Wireless Local Area Network)
- **What it is:** A LAN that uses **Wi-Fi (IEEE 802.11)** radio waves instead of Ethernet cables.
- **Example:** Your college Wi-Fi or corporate office Wi-Fi using Access Points (APs).

### 4. CAN (Campus Area Network)
- **Range:** Multiple nearby buildings owned by the same organization (**1–5 km**), e.g., your **B.Tech university campus** (Hostel block + Academic block + Library) or a corporate IT park (Infosys/TCS campus).
- **How it works:** Multiple LANs linked together via fiber-optic backbone cables.

### 5. MAN (Metropolitan Area Network)
- **Range:** Across an entire **city or metro area** (**10–50 km**).
- **Examples:** Cable TV network across a city, city-wide municipal Wi-Fi, ISP metro fiber ring connecting bank branches in Bengaluru.

### 6. WAN (Wide Area Network)
- **Range:** Across **countries, continents, or the whole planet** (100+ km to global).
- **Features:** Connects multiple LANs/MANs using leased lines, undersea fiber cables, MPLS, or satellites. Usually slower and higher latency than a LAN.
- **Biggest Example:** **The Internet** (the largest public WAN in the world).

### 7. SAN (Storage Area Network) — *Special Data Center Network*
- **What it is:** A dedicated high-speed private network built strictly to connect **enterprise servers to shared disk storage arrays** (covered in detail in Chapter 06).

---

## 3. Comparison Table of Network Types

| Type | Full Form | Typical Range | Ownership | Typical Speed | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PAN** | Personal Area Network | 1 – 10 m | Individual | Low–Medium | Phone + AirPods (Bluetooth) |
| **LAN** | Local Area Network | 10 m – 1 km | Private | Very High (1–10+ Gbps) | Home/Office Switch network |
| **WLAN** | Wireless LAN | 10 – 100 m | Private | Medium–High | Office Wi-Fi |
| **CAN** | Campus Area Network | 1 – 5 km | Single Org | High (1–40 Gbps) | University / IT Park |
| **MAN** | Metropolitan Area Network | 10 – 50 km | ISP / City | Medium–High | City Fiber / Cable ISP |
| **WAN** | Wide Area Network | 100 km – Global | Public / Telecoms | Varies (Lower than LAN) | Company Global Offices / Internet |

---

## 4. Network Architectures: Client-Server vs Peer-to-Peer (P2P)

### A. Client-Server Architecture
- **How it works:** One powerful central computer (**Server**) stays always ON and stores resources/data. Regular user devices (**Clients**) send requests to the server and get responses.
- **Examples:** Accessing `amazon.in`, checking Gmail, company Active Directory login.
- **Pros:**
  - Centralized security, authentication, and easy backups.
  - Scales well with dedicated server hardware and load balancers.
- **Cons:**
  - Server can become a **Single Point of Failure (SPOF)** or bottleneck if not replicated.
  - Higher cost for server infrastructure and maintenance.

### B. Peer-to-Peer (P2P) Architecture
- **How it works:** There is **no dedicated central server**. Every computer (called a **Peer**) acts as both a **client and a server** at the same time, sharing files directly with other peers.
- **Examples:** BitTorrent file sharing, Bitcoin/Blockchain nodes, small home workgroups (5 PCs sharing a printer).
- **Pros:**
  - Cheap (no expensive server needed) and easy to set up for very small groups.
  - Self-scaling in systems like torrents (more peers = more uploaders).
- **Cons:**
  - Poor central security (hard to enforce company-wide passwords or policies).
  - Hard to back up data scattered across 10 machines; if a peer turns off, its files vanish.

```
   CLIENT-SERVER                         PEER-TO-PEER (P2P)
     [ Server ]                        [Peer A] <---> [Peer B]
     /   |    \                            ^            ^
    v    v     v                           |            |
 [C1]  [C2]  [C3]                          v            v
                                       [Peer C] <---> [Peer D]
```

---

## 5. What to Remember (Quick Revision)

- **Size order:** `PAN < LAN < CAN < MAN < WAN`
- **LAN** = single building, fastest, privately owned. **WAN** = connects distant LANs across cities/countries via ISPs.
- **Client-Server** = used by almost every corporate company (central control, security, backups).
- **P2P** = decentralized, no dedicated server (torrents, blockchain, tiny home setups).

---

## 6. Corporate Interview Q&A

**Q1. What is the real difference between a LAN and a WAN besides distance?**  
> **Answer:** Besides distance, **ownership and Layer 2/3 tech** differ. A LAN is owned by one organization and uses cheap, ultra-fast Ethernet/Wi-Fi. A WAN crosses public property, so companies lease lines or MPLS/Internet circuits from telecom ISPs, adding cost, higher latency, and security needs (like VPNs).

**Q2. Why do enterprises prefer Client-Server over P2P?**  
> **Answer:** Enterprises need centralized **access control, logging, backups, and compliance**. In P2P, data sits scattered across user laptops with no single gatekeeper, making security and auditing a nightmare.

---

[← Previous: Chapter 01.3 — Encapsulation](../01-OSI-TCPIP/03-Encapsulation.md) | [Next: 02 — Topologies →](./02-Topologies.md)
