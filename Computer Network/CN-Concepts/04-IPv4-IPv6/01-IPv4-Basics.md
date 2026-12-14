[← Previous: Chapter 03.3 — Virtualization](../03-Ethernet-Virt/03-Virtualization.md) | [Next: 02 — Subnetting & NAT →](./02-Subnetting-NAT.md)

# Chapter 04.1 — IPv4 Basics, Classes & Special Addresses

## 1. What is an IP Address?

If a **MAC address** is your **Aadhaar / permanent fingerprint** (stays tied to your hardware), an **IP (Internet Protocol) address** is your **current postal mailing address** (changes when you move from home Wi-Fi to college Wi-Fi or an office network).

At **Layer 3 (Network Layer)**, every device on a network needs a unique IP address so routers know *where on Earth* to deliver packets.

---

## 2. Structure of IPv4

- **Length:** **32 bits = 4 Bytes**.
- **Written as:** **Dotted-Decimal Notation** — 4 numbers (called **Octets**, 8 bits each) separated by dots.
- **Range of each octet:** `0` to `255` (because $2^8 = 256$, so `00000000` to `11111111`).
- **Total possible IPv4 addresses:** $2^{32} \approx \mathbf{4.29 \text{ Billion}}$.

```
Dotted Decimal:     192    .    168    .     1     .    10
Binary (32 bits): 11000000 . 10101000  . 00000001  . 00001010
                  |<---- Network ID ---->|<--- Host ID --->|
```

### Every IPv4 Address Has Two Parts:
1. **Network ID (Prefix):** Identifies **which street/network** you are on (like your city + pin code). All devices in the same LAN share the same Network ID.
2. **Host ID:** Identifies **which specific device** on that network (like your house number).

### Quick Binary-to-Decimal Power Table (Memorize This!)
| Bit Position (Left → Right) | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Example: `192` | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| Example: `168` | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |

*(Just add the values where the bit is `1`! `128 + 64 = 192`; `128 + 32 + 8 = 168`.)*

---

## 3. Classful Addressing (Legacy System — Know for Exams & Foundations)

Originally in the 1980s, IPv4 addresses were divided into fixed **5 Classes (A, B, C, D, E)** based on the **first few bits** (or first octet value):

| Class | First Bits | First Octet Range | Default Subnet Mask | Network : Host Split | Usable Hosts per Network | Purpose |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| **A** | `0...` | `1 – 126` | `255.0.0.0` (`/8`) | `N . H . H . H` | $2^{24} - 2 = \mathbf{16,777,214}$ | Huge orgs / ISPs |
| **B** | `10..` | `128 – 191` | `255.255.0.0` (`/16`) | `N . N . H . H` | $2^{16} - 2 = \mathbf{65,534}$ | Universities, Mid-large firms |
| **C** | `110.` | `192 – 223` | `255.255.255.0` (`/24`) | `N . N . N . H` | $2^{8} - 2 = \mathbf{254}$ | Small offices, Home routers |
| **D** | `1110` | `224 – 239` | N/A | N/A | N/A | **Multicast** (video streaming, OSPF) |
| **E** | `1111` | `240 – 255` | N/A | N/A | N/A | Experimental / Military / Research |

> **Wait—where did `127` go?!** `127.0.0.0/8` sits between Class A and B and is reserved for **Loopback** testing (`127.0.0.1` = `localhost`, your own machine!).

### Why Did Classful Addressing Fail?
Suppose a startup needed **300 IPs**. Class C only gave **254** IPs (too small!), so they had to take a Class B block of **65,534** IPs—wasting over 65,200 IP addresses! This caused IPv4 exhaustion and led to **CIDR / Classless Addressing** (covered in the next file).

---

## 4. Public vs Private IPv4 Addresses (RFC 1918 — Interview Must-Know!)

- **Public IP:** Globally unique on the Internet, bought/leased from IANA/ISPs. Two servers on the public Internet can NEVER have the same public IP.
- **Private IP:** Free for anyone to use inside internal LANs (home, college, corporate office). **Routers on the public Internet drop Private IPs**—they cannot route directly on the Internet without **NAT**!

### The 3 Private IPv4 Ranges (Memorize Cold!)

| Class | Private Range | CIDR Block | Where Commonly Seen |
| :---: | :--- | :--- | :--- |
| **A** | `10.0.0.0` – `10.255.255.255` | **`10.0.0.0/8`** | Large corporate offices, AWS/Azure VPCs |
| **B** | `172.16.0.0` – `172.31.255.255` | **`172.16.0.0/12`** | Docker containers, mid-size office networks |
| **C** | `192.168.0.0` – `192.168.255.255` | **`192.168.0.0/16`** | Home Wi-Fi routers (`192.168.1.1` / `192.168.0.1`) |

*(Bonus Corporate Fact: **`100.64.0.0/10`** is reserved for **CGNAT** — Carrier-Grade NAT used by mobile ISPs like Jio/Airtel!)*

---

## 5. Special IPv4 Addresses You MUST Know

| Address / Range | Name | Meaning & Purpose |
| :--- | :--- | :--- |
| **`127.0.0.1`** (`127.0.0.0/8`) | **Loopback** (`localhost`) | Points back to your **own computer** (never leaves the NIC!). Used to test local TCP/IP stack and local dev servers. |
| **`169.254.0.0/16`** | **APIPA** (Link-Local) | Self-assigned automatically by Windows/macOS when **DHCP fails** (no DHCP server replied!). Means *"No valid network/Internet access"*. |
| **`0.0.0.0`** | **Unspecified / Default Route** | On a server: *"Listen on ALL local interfaces."* In a routing table (`0.0.0.0/0`): *"Default gateway for unknown destinations."* |
| **`255.255.255.255`** | **Limited Broadcast** | Sends packet to **everyone on the current local LAN** (does not cross routers). |

---

## 6. Unicast, Broadcast & Multicast

1. **Unicast (1-to-1):** One sender → One specific receiver (e.g., loading a webpage).
2. **Broadcast (1-to-All):** One sender → Every device in that subnet/broadcast domain (e.g., ARP request, DHCP Discover).
3. **Multicast (1-to-Selected Group):** One sender → Only devices subscribed to that group (`224.0.0.0 – 239.255.255.255`, e.g., OSPF routers listening on `224.0.0.5`, live IPTV).
4. **Anycast (1-to-Nearest):** Multiple servers worldwide share the **same IP**; routers deliver traffic to whichever server is **closest** (used by **Cloudflare DNS `1.1.1.1`**, Google DNS `8.8.8.8`, and CDNs!).

---

## 7. IPv4 Header & Fragmentation Basics

An IPv4 header is minimum **20 bytes** (up to 60 bytes with options). Key fields to know:
- **Version (4 bits):** `4` (for IPv4).
- **IHL (Header Length):** Usually `5` (meaning $5 \times 4 = 20$ bytes).
- **Total Length (16 bits):** Max packet size = **65,535 bytes**.
- **Identification, Flags (`DF`, `MF`), Fragment Offset:** Used for **IP Fragmentation**.
  - If a router gets a **1500-byte** packet and the next link has an **MTU of 600 bytes**, the router splits it into smaller fragments (unless the **DF = Don't Fragment** flag is `1`, in which case the router drops it and sends an ICMP error back!).
  - **MF (More Fragments) = `1`** on all pieces except the last piece (`MF = 0`).
  - **Fragment Offset** counts in units of **8 bytes** (so payload of non-last fragments must be divisible by 8!).
- **TTL (Time to Live — 8 bits):** Starts at `64` (Linux), `128` (Windows), or `255`. Every router decrements TTL by `1`. When `TTL == 0`, the packet is **dropped** (prevents infinite routing loops!).
- **Protocol (8 bits):** Tells Layer 3 what is inside: `1` = ICMP, `6` = TCP, `17` = UDP.
- **Header Checksum (16 bits):** Checks **only the IP header** for errors (recomputed at every router because TTL changes!).
- **Source IP (32 bits) & Destination IP (32 bits).**

---

## 8. What to Remember & Corporate Interview Q&A

- **IPv4 = 32 bits (4 octets, 0–255 each).**
- **Private Ranges:** `10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`.
- **`169.254.x.x` (APIPA)** = *"My DHCP failed!"*
- **`127.0.0.1`** = Loopback (`localhost`).
- **TTL** stops packets from looping forever across broken routers.

**Q1. If a colleague gets IP `169.254.45.12` on Windows and says Internet is down, what happened?**  
> **Answer:** That is an **APIPA (Automatic Private IP Addressing)** address (`169.254.0.0/16`). It means the laptop sent a DHCP Discover request, got **no reply from any DHCP server**, and assigned itself a link-local IP so it has no default gateway/Internet.

**Q2. What happens if `192.168.1.5` tries to reach the public Internet directly without NAT?**  
> **Answer:** Even if it left your home router, **ISP routers drop Private IPv4 source/destination packets** (RFC 1918 addresses are non-routable on the public Internet), and return traffic wouldn't know which of the millions of `192.168.1.5` homes worldwide to go back to!

**Q3. Why is the IPv4 Header Checksum recalculated at every router?**  
> **Answer:** Because every router **decrements the TTL field by 1**. Changing TTL changes the header bytes, so the router must update the IPv4 Header Checksum before forwarding. *(Note: IPv6 completely removed the header checksum to speed up routers!)*

---

[← Previous: Chapter 03.3 — Virtualization](../03-Ethernet-Virt/03-Virtualization.md) | [Next: 02 — Subnetting & NAT →](./02-Subnetting-NAT.md)
