[← Previous: 02 — Flow & Congestion Control](./02-Flow-Congestion.md) | [Next: Chapter 10.1 — Signals & Encoding →](../10-Physical-Delays/01-Signals-Encoding.md)

# Chapter 09.3 — UDP Internals, Reliable Data Transfer & QUIC (HTTP/3)

## 1. UDP Internals (8-Byte Simplicity)

Look how tiny a **UDP Header** is compared to TCP's 20 bytes:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- **Total Header = 8 Bytes ONLY** (4 fields × 2 bytes each!).
- **Checksum:** Verifies payload wasn't corrupted (optional in IPv4, **mandatory in IPv6**). If corrupted, UDP simply drops the datagram silently!
- **Message-Oriented (Unlike TCP Byte-Stream!):** If you send two `send()` calls of 100 bytes over UDP, the receiver reads two distinct 100-byte datagrams. In TCP, two writes can merge into one 200-byte stream read!

---

## 2. Principles of Reliable Data Transfer (RDT / ARQ Protocols)

How do transport/link protocols turn an **unreliable wire** (that drops or corrupts bits) into a **100% reliable channel**? Using **ARQ (Automatic Repeat Request)**: Checksums + ACKs + Sequence Numbers + Timers!

*(Very common in College Exams & GATE!)*

### 1. Stop-and-Wait ARQ
- **How it works:** Sender sends **1 packet**, then **stops and waits** for its `ACK` before sending Packet 2.
- **Problem:** **Horrible efficiency on long high-speed links!** Imagine sending 1 tiny truck across an 8-lane Delhi–Mumbai expressway and waiting until it reaches Mumbai and returns before sending Truck 2!
- **Efficiency Formula:**
  $$\eta = \frac{1}{1 + 2a}, \quad \text{where } a = \frac{T_{\text{prop}}}{T_{\text{trans}}}$$

### 2. Pipelined Protocols: Go-Back-N (GBN) vs Selective Repeat (SR)
Instead of waiting after every 1 packet, send a **Window of $N$ packets in flight** at once!

| Feature | **Go-Back-N (GBN)** | **Selective Repeat (SR)** |
| :--- | :--- | :--- |
| **Sender Window Size ($W_s$)** | $N \le 2^k - 1$ *(e.g. 3-bit seq → max 7)* | $N \le 2^{k-1}$ *(half of space, e.g. max 4)* |
| **Receiver Window Size ($W_r$)** | **`1`** (discards ALL out-of-order packets!) | **$N \le 2^{k-1}$** (buffers out-of-order packets!) |
| **ACK Type** | **Cumulative ACK** (`ACK 5` means 0–5 OK) | **Individual ACK** (each packet ACKed separately) |
| **If Packet 2 Drops (3, 4 sent)** | Receiver discards 3 & 4! Sender **retransmits 2, 3, AND 4** ("Go back to N"!) | Receiver saves 3 & 4 in buffer! Sender **retransmits ONLY Packet 2**! |
| **Bandwidth vs Complexity** | Wastes bandwidth on losses; simple receiver | **Saves bandwidth**; complex receiver buffers & timers |

*(Real TCP combines ideas from both: it buffers out-of-order segments like SR and supports SACK, while using cumulative ACKs like GBN!)*

---

## 3. Modern Transport Revolution: QUIC & HTTP/3

For 40+ years, the web ran on **HTTP over TCP + TLS**. Even after **HTTP/2** allowed multiplexing 10 files over 1 TCP connection, a hidden bug remained!

### The Problem With HTTP/2 Over TCP: **TCP Head-of-Line (HoL) Blocking**
Suppose your browser fetches `style.css`, `app.js`, and `logo.png` over **one TCP connection**:
- If **1 single packet** belonging to `style.css` drops on poor mobile 4G:
- **TCP stops delivering EVERYTHING**—even though `app.js` and `logo.png` arrived completely fine! The OS forces all streams to wait while TCP retransmits that 1 missing packet!

### Enter QUIC (Built by Google, Standardized as IETF RFC 9000 — Powers HTTP/3!)
**QUIC runs on top of UDP** and builds **reliability, congestion control, TLS 1.3 encryption, and independent streams right inside QUIC!**

```
       HTTP/2 Stack                     HTTP/3 Stack
  +--------------------+           +--------------------+
  |      HTTP/2        |           |      HTTP/3        |
  +--------------------+           +--------------------+
  |     TLS 1.3        |           |   QUIC (Streams +  |
  +--------------------+           |   Reliability +    |
  |        TCP         |           |   Built-in TLS1.3) |
  +--------------------+           +--------------------+
  |        IP          |           |        UDP         |
  +--------------------+           +--------------------+
                                   |        IP          |
                                   +--------------------+
```

### 4 Superpowers of QUIC (Mention These in Corporate Interviews!)
1. **Zero TCP Head-of-Line Blocking:** Streams are independent! If a packet for `style.css` drops, **only `style.css` pauses** while `app.js` and `logo.png` render immediately!
2. **Faster Handshake (1-RTT / 0-RTT):** Traditional HTTPS needs `TCP 3-way (1 RTT) + TLS (1–2 RTT) = 2–3 RTT` before sending HTTP. **QUIC combines Transport + TLS 1.3 into ONE single 1-RTT handshake** (and **0-RTT** on repeat visits!).
3. **Connection Migration (Wi-Fi ↔ 5G Seamless Switching!):** Traditional TCP ties connections to `(Client IP, Client Port)`. Walk out of your house and switch from Wi-Fi to 5G → IP changes → TCP breaks! **QUIC uses a 64-bit `Connection ID`**, so your YouTube/video stream doesn't even stutter when changing networks!
4. **Why UDP instead of modifying TCP?** Changing TCP requires updating billions of Windows/Linux OS kernels and old office middleboxes/firewalls that drop unknown TCP extensions. **UDP passes through existing routers easily**, and QUIC lives in **user-space apps/browsers** so Chrome/servers update it overnight!

---

## 4. What to Remember & Corporate Interview Q&A

- **UDP Header** = 8 bytes (no handshake, message-boundary preserving).
- **Stop-and-Wait** efficiency = $\frac{1}{1+2a}$.
- **GBN** = Receiver window `1`, Cumulative ACK, resends whole window on loss. **SR** = Buffers out-of-order, resends only lost packet ($W_s = W_r \le 2^{k-1}$).
- **QUIC (HTTP/3)** runs on **UDP**, fixes **TCP HoL blocking**, merges **TLS 1.3 (0/1-RTT)**, and supports **Connection Migration** via Connection IDs.

**Q1. If HTTP/3 runs on UDP, doesn't that make websites unreliable?**  
> **Answer:** **No!** QUIC runs *on top of* UDP, **not** as raw unreliable UDP. QUIC implements **its own packet numbers, ACKs, retransmissions, and congestion control** in user space—giving full TCP-grade reliability *plus* TLS 1.3 security, without TCP's Head-of-Line blocking!

**Q2. In Selective Repeat with a 4-bit sequence number field, what is the maximum valid window size?**  
> **Answer:** With $k = 4$ bits, total sequence numbers = $2^4 = 16$. For Selective Repeat, max window size is $2^{k-1} = 2^3 = \mathbf{8}$ (for both sender and receiver) so old and new sequence numbers never overlap ambiguously! *(For Go-Back-N, max sender window = $2^4 - 1 = 15$).*

---

[← Previous: 02 — Flow & Congestion Control](./02-Flow-Congestion.md) | [Next: Chapter 10.1 — Signals & Encoding →](../10-Physical-Delays/01-Signals-Encoding.md)
