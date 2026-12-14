[← Previous: 01 — Essential CLI Commands](./01-Network-Commands.md)

# Chapter 12.2 — Wireshark, Packet Debugging & "What Happens When You Type google.com?"

## 1. Wireshark & `tcpdump` Basics (Packet Analysis)

**Wireshark** (GUI) and **`tcpdump`** (Linux server CLI) are **Packet Sniffers**. They capture live frames directly off your network card so you can open and inspect **every single OSI layer** inside a real packet!

### Must-Know Wireshark Display Filters
*(Typed in the top filter bar after capturing packets)*

| Filter | What It Shows |
| :--- | :--- |
| `ip.addr == 192.168.1.50` | All packets to or from that IP |
| `tcp.port == 443` | Only HTTPS traffic |
| `dns` | Only DNS queries and answers |
| `http` | Unencrypted HTTP requests/responses (`GET`, `200 OK`) |
| `icmp` | Only `ping` and `traceroute` errors |
| `tcp.flags.syn == 1` | Every TCP connection attempt (`SYN` / `SYN-ACK`) |
| `tcp.analysis.retransmission` | **Goldmine!** Instantly highlights dropped/retried packets! |

### Quick `tcpdump` Commands for Linux Production Servers
*(Since cloud Linux servers have no GUI, you capture with `tcpdump` and open the `.pcap` file in Wireshark on your laptop!)*
- `sudo tcpdump -i eth0 port 443 -w capture.pcap` → Save HTTPS traffic on `eth0` to a file.
- `sudo tcpdump -ni any host 10.0.1.5 and port 5432` → Live inspect DB traffic without DNS slowdown (`-n`).

---

## 2. Common Real-World Network Bugs & How to Spot Them

1. **MTU Black Hole (Websites freeze half-loaded, small `ping` works!):**
   - Large 1500-byte packets with `DF` (Don't Fragment) hit a VPN/PPPoE tunnel with `MTU = 1400` where a misconfigured firewall blocks `ICMP Fragmentation Needed`!
   - *Fix:* Lower MTU or enable **TCP MSS Clamping**.
2. **Duplicate IP Address Conflict:**
   - Two devices accidentally have the same static IP → erratic drops! Spot with **Gratuitous ARP** or `arp -a` seeing MAC flicker.
3. **High Retransmissions in Wireshark:**
   - Seeing lots of `TCP Dup ACK` / `TCP Retransmission` = packet loss on Wi-Fi, faulty Cat6 cable, or congested ISP link!

---

## 3. THE #1 CORPORATE INTERVIEW QUESTION OF ALL TIME

> **"Explain everything that happens behind the scenes when you open a browser, type `https://google.com`, and press Enter!"**

This single question tests **ALL 12 CHAPTERS** at once! Memorize this clean **8-Step Story** and you will crush any SDE, Cloud, DevOps, or Network Engineering interview:

### Step 1 — URL Parsing & HSTS Check (Browser / App Layer)
- Browser checks if URL is valid (`https://`, host `google.com`, default port `443`).
- Checks **HSTS list** (forces HTTPS directly without hitting insecure port `80`).

### Step 2 — DNS Resolution: Finding Google's IP (Ch 05)
- Browser checks **Browser Cache → OS Cache → `/etc/hosts`**.
- Cache miss? Laptop asks configured **DNS Resolver** (`8.8.8.8` / ISP) via **UDP Port 53**.
- Resolver runs iterative lookups (**Root `.` → `.com` TLD → Google Authoritative NS**) and returns IPv4 `A` / IPv6 `AAAA` record (e.g., `142.250.183.14` — often the nearest **Anycast / CDN PoP**!).

### Step 3 — Routing & ARP: Finding the Next Hop MAC (Ch 04, Ch 05, Ch 08)
- Laptop checks Subnet Mask: Is `142.250.183.14` in my local LAN (`192.168.1.0/24`)? **No!**
- So laptop looks up its **Default Gateway** (`192.168.1.1`).
- If Router's MAC isn't in ARP Cache → Laptop broadcasts an **ARP Request** (`FF:FF:FF:FF:FF:FF`) → Router replies Unicast with its **MAC address**.

### Step 4 — TCP 3-Way Handshake (Ch 09)
- Laptop picks an **Ephemeral Source Port** (e.g., `54321`) and initiates a TCP connection to `142.250.183.14:443`:
  1. Client → Server: **`SYN`** (`seq = x`)
  2. Server → Client: **`SYN + ACK`** (`seq = y, ack = x + 1`)
  3. Client → Server: **`ACK`** (`seq = x + 1, ack = y + 1`)
- *(Note: If the browser uses **HTTP/3 / QUIC**, Steps 4 & 5 combine into a single **1-RTT/0-RTT UDP QUIC handshake**!)*

### Step 5 — Encapsulation & Physical Trip Across the Internet (Ch 01, Ch 04, Ch 07, Ch 08)
- Every packet gets wrapped: `HTTP → TLS → TCP → IP → Ethernet/Wi-Fi Frame`.
- Your **Home Router performs PAT/NAT** (swapping Private IP `192.168.1.25` → Public IP).
- Packet travels through ISP routers (**BGP / OSPF** forwarding, swapping L2 MAC headers at every hop while keeping Dest IP intact) until reaching Google's edge!

### Step 6 — TLS 1.3 Handshake (Security / HTTPS — Preview for `CN-Secuirity`)
- Before sending HTTP, Client and Server negotiate **TLS encryption**:
  1. `ClientHello` (supported cipher suites + key share).
  2. `ServerHello` + **Digital Certificate** (proving it is truly `google.com` via CA chain!) + key share.
  3. Both derive the **shared symmetric session key** (AES-GCM) — all traffic from now on is encrypted!

### Step 7 — HTTP Request, Load Balancer & Server Response (Ch 05, Ch 06, Ch 07)
- Browser sends encrypted `GET / HTTP/2` (or HTTP/3).
- At Google's Data Centre (**Spine-Leaf**), a **Reverse Proxy / Load Balancer** terminates TLS and routes the request to an available web server/microservice.
- Server responds **`200 OK`** with HTML, CSS, and JS!

### Step 8 — Browser Rendering & Connection Close (Ch 09)
- Browser parses HTML → builds **DOM + CSSOM**, executes JS, fetches images/APIs (reusing the persistent HTTP/2 or QUIC connection), and paints the Google homepage on your screen!
- Later, idle TCP connections close cleanly via **4-Way Termination (`FIN → ACK → FIN → ACK`)**.

---

## 4. Final Words & Next Step (`CN-Secuirity`)

Congratulations! Completing Chapters 01–12 gives you a rock-solid, end-to-end understanding of **how modern Computer Networks, Cloud VPCs, Data Centres, Transport Protocols, and Linux/CLI Debugging actually work**—ready for B.Tech exams, GATE fundamentals, and corporate interviews!

Next up when you are ready: we can build **`CN-Secuirity`** covering Cryptography, TLS/SSL Handshake internals, PKI & Certificates, IPsec/WireGuard VPNs, Firewalls/WAF, Zero Trust, and Network Attacks (SYN Flood, ARP Spoofing, DNS Poisoning, MITM, DDoS).

---

[← Previous: 01 — Essential CLI Commands](./01-Network-Commands.md)
