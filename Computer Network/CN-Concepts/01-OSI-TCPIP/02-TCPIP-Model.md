[← Previous: 01 — OSI Model](./01-OSI-Model.md) | [Next: 03 — Encapsulation →](./03-Encapsulation.md)

# Chapter 01.2 — The TCP/IP Model & OSI vs TCP/IP

## 1. What is the TCP/IP Model?

While the **OSI model** was designed by a committee as an ideal theoretical textbook guide, the **TCP/IP model** (also called the **DoD Model** or **Internet Protocol Suite**) was built practically in the 1970s by **DARPA** for ARPANET—the ancestor of today's Internet.

Simply put:
- **OSI Model** = *"How networks should ideally be taught and explained"* (7 layers).
- **TCP/IP Model** = *"How the real Internet actually works in code and hardware"* (4 original layers, or 5 modern layers).

---

## 2. The 4-Layer vs 5-Layer TCP/IP Model

In textbooks and corporate interviews, you will hear both **4 layers** (RFC 1122 original) and **5 layers** (Kurose & Ross / Tanenbaum hybrid model). Here is how they look side by side with OSI:

```
   OSI Model (7 Layers)          TCP/IP 5-Layer (Modern)        TCP/IP 4-Layer (Original)
+------------------------+      +------------------------+      +------------------------+
| 7. Application         |      |                        |      |                        |
+------------------------+      | 5. Application         |      | 4. Application         |
| 6. Presentation        | ---> |    (HTTP, DNS, TLS,    | ---> |    (HTTP, DNS, TLS,    |
+------------------------+      |     SMTP, SSH, FTP)    |      |     SMTP, SSH, FTP)    |
| 5. Session             |      |                        |      |                        |
+------------------------+      +------------------------+      +------------------------+
| 4. Transport           | ---> | 4. Transport (TCP/UDP) | ---> | 3. Transport (TCP/UDP) |
+------------------------+      +------------------------+      +------------------------+
| 3. Network             | ---> | 3. Network (IP, ICMP)  | ---> | 2. Internet (IP, ICMP) |
+------------------------+      +------------------------+      +------------------------+
| 2. Data Link           | ---> | 2. Data Link (MAC)     |      |                        |
+------------------------+      +------------------------+ ---> | 1. Network Access      |
| 1. Physical            | ---> | 1. Physical (Wires)    |      |    (Link + Physical)   |
+------------------------+      +------------------------+      +------------------------+
```

> **Exam & Interview Tip:** If a question asks *"How many layers does TCP/IP have?"*, say: **"Originally 4 layers (Network Access, Internet, Transport, Application), though modern textbooks like Kurose & Ross also teach a 5-layer version separating Physical and Data Link."** That answer shows total clarity!

---

## 3. Layer-by-Layer Breakdown of the TCP/IP Model

### 1. Network Access Layer (Link + Physical)
- **Equivalent OSI Layers:** Layer 1 (Physical) + Layer 2 (Data Link).
- **What it does:** Takes IP packets from the Internet layer and actually puts them onto physical hardware (Ethernet cable, Wi-Fi radio, Fiber).
- **Key Protocols/Tech:** Ethernet (IEEE 802.3), Wi-Fi (802.11), ARP, PPP, MAC addressing.

### 2. Internet Layer (Network Layer)
- **Equivalent OSI Layer:** Layer 3 (Network).
- **What it does:** Handles **logical addressing (IP)** and **routing** across interconnected networks. Ensures a packet launched in India can reach a server in the USA across dozens of ISP routers.
- **Key Protocols:** **IPv4, IPv6, ICMP, IGMP, IPsec, OSPF, BGP** (routing protocols).
- **Why called "Internet" Layer?** Because its job is **inter-networking** (connecting multiple independent networks together).

### 3. Transport Layer
- **Equivalent OSI Layer:** Layer 4 (Transport).
- **What it does:** Provides **process-to-process communication** between apps running on end hosts.
- **Two Main Workhorses:**
  - **TCP (Transmission Control Protocol):** Reliable, ordered, connection-oriented (3-way handshake, ACKs, retries, flow & congestion control). Used by Web, Email, File Transfer.
  - **UDP (User Datagram Protocol):** Fast, lightweight, connectionless, no guarantee of delivery. Used by DNS, Video calls, Gaming, Live Streaming.
  - *(Modern addition: **QUIC** over UDP, powering HTTP/3).*

### 4. Application Layer
- **Equivalent OSI Layers:** Layer 5 (Session) + Layer 6 (Presentation) + Layer 7 (Application).
- **Why combined?** In real software, developers handle formatting (JSON/UTF-8), encryption (TLS), session tokens (Cookies/JWT), and app logic (HTTP) all inside the application stack—so separating 5, 6, and 7 strictly in OS kernels wasn't practical.
- **Key Protocols:** HTTP, HTTPS, DNS, DHCP, SMTP, POP3, IMAP, FTP, SSH, SNMP, NTP.

---

## 4. OSI Model vs TCP/IP Model — Direct Comparison

| Feature | OSI Model | TCP/IP Model |
| :--- | :--- | :--- |
| **Full Form** | Open Systems Interconnection | Transmission Control Protocol / Internet Protocol |
| **Developed By** | ISO (1984) | US DoD / DARPA (1970s) |
| **Number of Layers** | **7 layers** | **4 layers** (or 5 in modern textbooks) |
| **Approach** | **Theoretical first**, protocols came later | **Protocols built first**, model came after |
| **Usage in Real World** | Reference, teaching & troubleshooting terminology | **Runs the actual global Internet** |
| **Layers 5, 6, 7** | Separate (Session, Presentation, Application) | Merged into a single **Application** layer |
| **Layers 1, 2** | Separate (Physical, Data Link) | Merged into **Network Access** (in 4-layer model) |
| **Transport Guarantees** | Connection-oriented & Connectionless both supported conceptually | **TCP** (connection-oriented) and **UDP** (connectionless) |
| **Strictness** | Strict layer boundaries | Flexible / looser boundaries |

---

## 5. Why Did TCP/IP Win Over OSI in Reality?

1. **Speed to Market:** TCP/IP already had working open-source software (in BSD Unix) while OSI committees were still arguing over standards on paper.
2. **Simplicity:** Merging Session & Presentation into Application matched how programmers actually write network apps.
3. **Flexibility:** TCP/IP worked over any physical medium (Ethernet, fiber, satellite, radio) without forcing rigid hardware standards.

---

## 6. What to Remember (Quick Revision)

- **OSI = 7 layers** (Reference model for learning & debugging).
- **TCP/IP = 4 layers** (Real Internet stack: *Network Access → Internet → Transport → Application*).
- **OSI Layers 5 + 6 + 7 = TCP/IP Application Layer.**
- **OSI Layer 3 = TCP/IP Internet Layer.**
- **TCP/IP is protocol-first; OSI is model-first.**

---

## 7. Corporate Interview Q&A

**Q1. If the Internet runs on TCP/IP, why do engineers still study the OSI model?**  
> **Answer:** Because OSI gives a universal troubleshooting vocabulary. Separating Layer 1 (cable/signal) from Layer 2 (MAC/switch) and separating Session/Presentation (TLS/auth/encoding) from Application (HTTP logic) helps engineers pinpoint bugs faster.

**Q2. Where does TLS/SSL (HTTPS encryption) fit in OSI vs TCP/IP?**  
> **Answer:** In the **OSI model**, TLS is placed at **Layer 6 (Presentation)** (with session management aspects in Layer 5). In the **TCP/IP model**, TLS sits inside the **Application Layer** (right above Transport TCP and below HTTP).

---

[← Previous: 01 — OSI Model](./01-OSI-Model.md) | [Next: 03 — Encapsulation →](./03-Encapsulation.md)
