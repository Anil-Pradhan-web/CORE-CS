[← Previous: Chapter 04.3 — IPv6](../04-IPv4-IPv6/03-IPv6.md) | [Next: 02 — DHCP, ARP & ICMP →](./02-DHCP-ARP-ICMP.md)

# Chapter 05.1 — Ports, Sockets, TCP & UDP Overview

## 1. What Are Ports and Sockets?

Imagine your laptop has IP `192.168.1.10`. At the exact same moment, you have **Chrome**, **Spotify**, **Zoom**, and **VS Code** running. When a packet arrives at your laptop's IP, how does the OS know whether to hand it to Chrome or Zoom?

**Port Numbers!**
- **IP Address** = Building street address (finds the *computer*).
- **Port Number (16-bit: `0` to `65535`)** = Apartment / Desk number inside that building (finds the *exact application*).
- **Socket** = **`IP Address + Port Number`** (e.g., `192.168.1.10:54321` talking to `142.250.183.14:443`).

### The 3 Port Ranges (Memorize!)

| Port Range | Category | Purpose |
| :--- | :--- | :--- |
| **`0 – 1023`** | **Well-Known Ports** | Reserved for standard core protocols (`80` HTTP, `443` HTTPS, `22` SSH, `53` DNS). |
| **`1024 – 49151`** | **Registered Ports** | Assigned to popular apps/databases (`3306` MySQL, `5432` PostgreSQL, `6379` Redis, `3389` RDP). |
| **`49152 – 65535`** | **Dynamic / Ephemeral Ports** | Temporary client source ports randomly picked by your OS for outgoing tabs/requests! |

---

## 2. TCP vs UDP (Quick Core Overview)

*(We cover TCP internals, congestion control, and QUIC deeply in Chapter 09!)*

### TCP (Transmission Control Protocol) — *"Registered Post with Signature"*
- **Connection-oriented:** Performs a **3-Way Handshake** (`SYN → SYN-ACK → ACK`) before sending data.
- **Reliable & Ordered:** Guarantees every byte arrives, in exact order, without duplicates (uses ACKs, Sequence Numbers, Retransmissions).
- **Flow & Congestion Controlled:** Slows down if receiver or network gets overloaded.
- **Cost:** Higher overhead (20-byte header) and slightly slower setup.
- **Used for:** Web (`HTTP/HTTPS`), Email (`SMTP/IMAP`), File transfer (`FTP/SFTP`), Remote login (`SSH`), Databases.

### UDP (User Datagram Protocol) — *"Throwing Postcards"*
- **Connectionless:** No handshake—just fire packets immediately!
- **Unreliable / Best-Effort:** No ACKs, no retries, packets can drop or arrive out of order.
- **Fast & Lightweight:** Tiny **8-byte header**, zero handshake delay, no head-of-line stalling.
- **Used for:** **DNS**, **DHCP**, **Live Video/Audio calls (Zoom, VoIP)**, **Online Gaming**, **Streaming (QUIC/HTTP3)**, **NTP**, **SNMP**.

| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Guaranteed delivery & order | No guarantee (App handles if needed) |
| **Header Size** | 20 bytes (min) | **8 bytes** |
| **Speed / Latency** | Moderate (handshake + ACKs) | **Very Fast / Low Latency** |
| **Broadcast/Multicast** | No (1-to-1 only) | **Yes** |

---

## 3. Top 18 Port Numbers Cheat Sheet (MUST MEMORIZE FOR INTERVIEWS!)

| Port | Protocol | Transport | What It Does |
| :---: | :--- | :---: | :--- |
| **20 / 21** | **FTP** | TCP | File Transfer (`21` = Control commands, `20` = Data transfer) |
| **22** | **SSH / SFTP / SCP** | TCP | Encrypted remote terminal & secure file copy |
| **23** | **Telnet** | TCP | **Unencrypted** remote login (insecure—never use in prod!) |
| **25** | **SMTP** | TCP | Sending email between mail servers (`587` for secure client submit) |
| **53** | **DNS** | **UDP** / TCP | Domain name to IP translation (UDP for normal queries; TCP for zone transfers / large replies) |
| **67 / 68** | **DHCP** | **UDP** | Auto IP assignment (`67` = Server, `68` = Client) |
| **69** | **TFTP** | **UDP** | Trivial lightweight FTP (used for router backups & PXE network booting) |
| **80** | **HTTP** | TCP | Unencrypted web traffic |
| **110** | **POP3** | TCP | Retrieve email (old style, downloads locally) (`995` = POP3S) |
| **123** | **NTP** | **UDP** | Clock/Time synchronization across servers |
| **143** | **IMAP** | TCP | Retrieve & sync email across multiple devices (`993` = IMAPS) |
| **161 / 162** | **SNMP** | **UDP** | Network monitoring (`161` = Queries/Polling, `162` = Alert Traps) |
| **389 / 636** | **LDAP / LDAPS** | TCP | Directory authentication (Active Directory) |
| **443** | **HTTPS** | TCP (or UDP/QUIC) | Encrypted web traffic (HTTP + TLS) |
| **445** | **SMB** | TCP | Windows file & printer sharing |
| **3389** | **RDP** | TCP / UDP | Windows Remote Desktop GUI |

*(Extra Backend Ports Corporate Devs Love: `3306` MySQL, `5432` PostgreSQL, `6379` Redis, `27017` MongoDB, `8080` Alt HTTP/Proxy.)*

---

## 4. Memory Tricks for Ports

- **20/21, 22, 23, 25:** Early 20s = File (`20/21 FTP`), Shell (`22 SSH`), Old Shell (`23 Telnet`), Mail Send (`25 SMTP`).
- **UDP Squad (No Handshake Needed):** **"Do Don't Tell Stupid News"** → **D**NS (`53`), **D**HCP (`67/68`), **T**FTP (`69`), **S**NMP (`161/162`), **N**TP (`123`).
- **Web Duo:** `80` (HTTP) & `443` (HTTPS).
- **Email Trio:** Send = `25` (**S**MTP), Receive = `110` (POP3) & `143` (IMAP).

---

## 5. Corporate Interview Q&A

**Q1. Why does DNS use UDP port 53 instead of TCP?**  
> **Answer:** A typical DNS query is tiny—it fits in **one single packet** (`< 512 bytes`). Using TCP would require a 3-way handshake + teardown (extra RTTs) just to ask one quick question! However, **DNS uses TCP port 53** when responses exceed size limits (like DNSSEC) or during **Zone Transfers** between primary/secondary DNS servers.

**Q2. Why do Zoom/Google Meet and online games prefer UDP over TCP?**  
> **Answer:** In live video/gaming, **speed beats perfection**. If 1 video frame gets lost, waiting for TCP to pause everything, retransmit, and deliver a 2-second-old frame causes ugly lag/stuttering. UDP drops the old frame and moves right to the live stream!

---

[← Previous: Chapter 04.3 — IPv6](../04-IPv4-IPv6/03-IPv6.md) | [Next: 02 — DHCP, ARP & ICMP →](./02-DHCP-ARP-ICMP.md)
