[← Previous: 01 — Signals & Encoding](./01-Signals-Encoding.md) | [Next: 03 — Error Control →](./03-Error-Control.md)

# Chapter 10.2 — Network Delays, RTT, Throughput & BDP

*(Guaranteed numericals in B.Tech Exams & GATE, and essential intuition for Backend/Cloud Latency Tuning!)*

---

## 1. The 4 Components of Packet Delay (Total Nodal Delay)

When a packet arrives at a router and travels across a link to the next router, it experiences **4 delays**:

$$d_{\text{nodal}} = d_{\text{proc}} + d_{\text{queue}} + d_{\text{trans}} + d_{\text{prop}}$$

### 1. Processing Delay ($d_{\text{proc}}$)
- Time a router takes to **examine the packet header**, check CRC/TTL, and look up its routing table.
- Typically **microseconds ($\mu\text{s}$)** or tiny fractions of a millisecond.

### 2. Queuing Delay ($d_{\text{queue}}$)
- Time the packet sits waiting in the router's **output buffer queue** behind other packets ahead of it!
- **Most unpredictable delay!**
  - Empty network → `0 ms`.
  - Heavy congestion → tens of milliseconds, and if the queue fills completely → **Packet Loss (Tail Drop)!**

### 3. Transmission Delay ($d_{\text{trans}}$) — *"Pushing the Packet Onto the Wire"*
- Time needed to push all bits of the packet onto the link.
- **Formula:**
  $$d_{\text{trans}} = \frac{L}{R}$$
  - $L$ = Packet size in **bits** (Remember: `1 Byte = 8 bits`!)
  - $R$ = Link Bandwidth / Transmission Rate in **bits per second (bps)**

### 4. Propagation Delay ($d_{\text{prop}}$) — *"Traveling Across Distance"*
- Time for **1 bit** to travel physically from Router A to Router B along the cable.
- **Formula:**
  $$d_{\text{prop}} = \frac{d}{s}$$
  - $d$ = Physical length of the link in **meters**
  - $s$ = Speed of signal in that medium ($\approx \mathbf{2 \times 10^8\text{ m/s}}$ in copper/fiber; $3 \times 10^8\text{ m/s}$ in vacuum/air!)

---

## 2. The Toll Booth & Highway Analogy (Never Confuse Transmission vs Propagation!)

Imagine a **Caravan of 10 Cars** (1 Packet = 10 bits) entering a toll booth toward a highway:
- **Toll Booth Speed ($R$):** Takes 12 seconds per car to pass through the booth → Pushing all 10 cars onto the highway takes `10 × 12s = 120s` → That is **Transmission Delay ($L/R$)**! *(Depends on how wide/fast the link is & packet size).*
- **Highway Speed ($s$) over 100 km ($d$):** Cars drive at `100 km/h` → Reaching the next city takes `1 hour` → That is **Propagation Delay ($d/s$)**! *(Depends ONLY on distance and speed of light—buying a faster 10 Gbps NIC will NOT shorten fiber distance from India to New York!)*

---

## 3. Solved Numerical Example

**Problem:** A packet of size **$L = 1,500\text{ Bytes}$** is sent over a **$10\text{ Mbps}$** fiber link of length **$d = 2,000\text{ km}$** (signal speed $s = 2 \times 10^8\text{ m/s}$). Ignore processing & queuing delays. Find **Transmission Delay**, **Propagation Delay**, and **Total One-Way Delay**.

**Step 1 — Convert EVERYTHING to Bits, Meters, and Seconds!**
- $L = 1,500 \times 8 = \mathbf{12,000\text{ bits}}$
- $R = 10\text{ Mbps} = 10 \times 10^6\text{ bps} = \mathbf{10^7\text{ bps}}$
- $d = 2,000\text{ km} = \mathbf{2 \times 10^6\text{ meters}}$

**Step 2 — Calculate Transmission Delay ($L/R$):**
$$d_{\text{trans}} = \frac{12,000}{10^7} = 1.2 \times 10^{-3}\text{ s} = \mathbf{1.2\text{ ms}}$$

**Step 3 — Calculate Propagation Delay ($d/s$):**
$$d_{\text{prop}} = \frac{2 \times 10^6}{2 \times 10^8} = 0.01\text{ s} = \mathbf{10\text{ ms}}$$

**Step 4 — Total One-Way Delay:**
$$d_{\text{total}} = 1.2\text{ ms} + 10\text{ ms} = \mathbf{11.2\text{ ms}}$$

*(Notice how for long distances like 2,000 km, **Propagation Delay dominates**! On a 1-meter LAN cable, **Transmission Delay dominates**!)*

---

## 4. Latency, RTT, Jitter, Throughput & Bottleneck Link

1. **Latency & RTT (Round-Trip Time):**
   - **One-way latency:** Time from sender to receiver.
   - **RTT:** Time for a tiny packet to travel **Sender → Receiver → back to Sender** ($\approx 2 \times d_{\text{prop}}$). `ping` measures RTT!
2. **Jitter:** **Variation in delay** from packet to packet!
   - If packets arrive at `20ms, 21ms, 19ms` → Low jitter (smooth Zoom call).
   - If packets arrive at `20ms, 180ms, 25ms, 300ms` → High jitter (robotic choppy audio!).
3. **Throughput & Bottleneck Link:**
   - **Bandwidth** = theoretical max capacity; **Throughput** = actual successful data rate achieved!
   - If a file travels over 3 links: Server (`1 Gbps`) → Core (`10 Gbps`) → Home Wi-Fi (`50 Mbps`) → Your max End-to-End Throughput is limited by the **Bottleneck Link = `50 Mbps`**!
   $$\text{Throughput} = \min(R_1, R_2, R_3, \dots, R_n)$$

---

## 5. Bandwidth-Delay Product (BDP) — *"How Big Is the Pipe?"*

$$\text{BDP} = R \times \text{RTT}$$

**BDP** tells you **how many bits can be "in flight" inside the network pipe at the same time** before the first bit's ACK even returns!
- *Example:* $R = 1\text{ Gbps}$ ($10^9\text{ bps}$), $\text{RTT} = 100\text{ ms}$ ($0.1\text{ s}$):
  $$\text{BDP} = 10^9 \times 0.1 = 10^8\text{ bits} = \mathbf{12.5\text{ MB}}$$
- **Why does this matter in corporate performance?** If your TCP Receive Window (`rwnd`) is tiny (say `64 KB`) on a `12.5 MB` BDP path, your 1 Gbps link will sit **99% idle** waiting for ACKs! That's why modern TCP enables **Window Scaling** to let `rwnd` scale up to megabytes!

---

## 6. What to Remember & Corporate Interview Q&A

- **Transmission Delay ($L/R$)** depends on **Packet Size ($L$) and Bandwidth ($R$)**.
- **Propagation Delay ($d/s$)** depends on **Distance ($d$) and Medium Speed ($s$)**.
- **Throughput** = slowest **Bottleneck Link** ($\min R_i$).
- **Jitter** = variance in packet delay (kills VoIP/gaming).
- **BDP = $R \times \text{RTT}$** = pipe capacity in bits.

**Q1. If you upgrade a Mumbai–London submarine fiber link from 10 Gbps to 100 Gbps, will your `ping` RTT drop by 10×?**  
> **Answer:** **No!** `ping` sends tiny packets whose `L/R` transmission delay is near zero—almost 100% of `ping` RTT comes from **Propagation Delay ($d/s$)**, which is strictly limited by the physical speed of light in glass (~$2 \times 10^8\text{ m/s}$) and distance! Upgrading from 10G to 100G improves **Throughput** (huge downloads finish faster), not **Propagation Latency**.

**Q2. You have a 100 Mbps fiber connection, yet downloads from a specific server max out at 10 Mbps. What are the common causes?**  
> **Answer:** Either a **Bottleneck link** on the server's side (10 Mbps upload cap), **TCP Window Scaling / small BDP buffer**, or **packet loss** causing TCP Congestion Control (`cwnd`) to repeatedly halve its speed!

---

[← Previous: 01 — Signals & Encoding](./01-Signals-Encoding.md) | [Next: 03 — Error Control →](./03-Error-Control.md)
