[← Previous: 01 — TCP Handshake & States](./01-TCP-Handshake-State.md) | [Next: 03 — UDP, RDT & QUIC →](./03-UDP-RDT-QUIC.md)

# Chapter 09.2 — TCP Flow Control & Congestion Control

Many students confuse **Flow Control** and **Congestion Control** in interviews. Nail this distinction first:

- **Flow Control (`rwnd`):** Protects **THE RECEIVER** from drowning! *(Fast server vs slow laptop/phone app reading slowly).*
- **Congestion Control (`cwnd`):** Protects **THE NETWORK (ROUTERS)** from traffic jams! *(Too many senders flooding intermediate Internet links).*

> **Golden Rule:** At any moment, the maximum unacknowledged bytes a TCP sender can put on the wire is:  
> $$\text{Effective Send Window} = \min(\mathbf{cwnd}, \mathbf{rwnd})$$

---

## 1. TCP Flow Control (Sliding Window & `rwnd`)

Every TCP receiver sets aside a RAM **Receive Buffer**. As the receiver sends ACKs back to the sender, it writes the **remaining free space** inside the TCP Header's **Window Size field (`rwnd`)**.

```
[ Sender ] === Sends 4 KB ===> [ Receiver Buffer (Capacity: 10 KB, App slow!) ]
[ Sender ] <-- ACK, rwnd=6KB-- [ Receiver: "Hey, I only have 6 KB free left!" ]
```

### Special Flow Control Edge Cases
1. **Zero Window (`rwnd = 0`):** If the receiver's app freezes and its buffer fills completely, it sends `rwnd = 0`. The sender **pauses sending**!
   - *Deadlock Risk:* What if the receiver later frees space and sends a `rwnd = 4KB` update, and *that packet gets lost*? Both sides would wait forever!
   - *Solution:* Sender runs a **Persist Timer** and periodically sends tiny **1-byte Window Probes** until `rwnd > 0`.
2. **Silly Window Syndrome & Nagle's Algorithm:**
   - Sending 1-byte payloads inside 40-byte TCP+IP headers wastes 97% bandwidth!
   - **Nagle's Algorithm (Sender-side):** Buffer tiny writes together until either a full **MSS (Maximum Segment Size, ~1460 bytes)** builds up OR the previous ACK returns. *(Note: Turn OFF Nagle via `TCP_NODELAY` for low-latency gaming/SSH/real-time APIs!)*

---

## 2. TCP Congestion Control (`cwnd`)

Routers don't send explicit slowdown messages to TCP senders—so how does TCP guess the network is congested? **By watching for Packet Loss!**

### Two Signals of Network Congestion
1. **Severe Congestion (RTO Timeout):** Sender gets **zero ACKs** before its **Retransmission Timer (RTO)** expires → *"The highway is totally jammed!"*
2. **Mild Congestion (3 Duplicate ACKs):** Receiver gets Packets 1, 3, 4, 5 (Packet 2 dropped!), so it keeps shouting *"Send me 2! Send me 2! Send me 2!"* → Sender sees **3 Duplicate ACKs** → *"Only 1 packet dropped, traffic is still moving!"* (**Fast Retransmit**: resend Packet 2 immediately without waiting for timeout!).

---

## 3. The 3 Phases of TCP Congestion Control (Tahoe & Reno)

TCP tracks two variables:
- **`cwnd` (Congestion Window):** Current send rate limit.
- **`ssthresh` (Slow Start Threshold):** Speed limit where growth shifts from fast (exponential) to cautious (linear).

```
cwnd (MSS)
  ^
  |               /\        <-- 3 Dup ACKs (TCP Reno: Fast Recovery halves cwnd!)
  |              /  \  /\
  |             /    \/  \
  |            /  (Congestion Avoidance: +1 per RTT - Linear!)
  |     ssthresh ---------
  |          / |
  |         /  |  <-- Slow Start: Doubles every RTT (Exponential!)
  |        /   |
  |       /    |   [If Timeout -> cwnd drops all the way back to 1!]
  +-------------------------------------------------------------> Time (RTT)
```

### Phase 1: Slow Start *(Exponential Growth!)*
- Starts small (`cwnd = 1` or `10 MSS` in modern OSes).
- For **every ACK received**, `cwnd` increases by `+1 MSS` → which means **`cwnd` DOUBLES every RTT** (`1 → 2 → 4 → 8 → 16...`)!
- *(Why called "Slow Start" if it doubles exponentially? Because it starts slowly at 1 MSS instead of blasting full link speed immediately!)*
- Continues until `cwnd >= ssthresh` (or packet loss occurs).

### Phase 2: Congestion Avoidance — **AIMD** *(Linear Growth!)*
- Once `cwnd` crosses `ssthresh`, TCP switches from doubling to **Additive Increase**: **`cwnd` grows by only `+1 MSS` per full RTT** (`16 → 17 → 18 → 19...`), gently probing for max bandwidth.
- **AIMD = Additive Increase, Multiplicative Decrease:** Increase smoothly (`+1`), slash sharply on loss (`÷ 2`). Ensures **TCP Fairness** across competing users!

### Phase 3: Reaction to Loss — **TCP Tahoe vs TCP Reno** *(Classic Exam & Interview Question!)*

| Event | **TCP Tahoe** (Older) | **TCP Reno** (Standard Classic) |
| :--- | :--- | :--- |
| **On RTO Timeout** | `ssthresh = cwnd / 2`, **`cwnd = 1`**, restart Slow Start | `ssthresh = cwnd / 2`, **`cwnd = 1`**, restart Slow Start |
| **On 3 Duplicate ACKs** | `ssthresh = cwnd / 2`, **`cwnd = 1`**, restart Slow Start ❌ | **Fast Retransmit + Fast Recovery:** `ssthresh = cwnd / 2`, **`cwnd = ssthresh`** (halved, NOT reset to 1!), then linear Avoidance ✅ |

### Modern Bonus (Impress Corporate Interviewers!)
- **TCP CUBIC:** Default in Linux/Windows/macOS today—uses a cubic curve instead of straight line to fill ultra-high-speed gigabit/fiber links faster!
- **TCP BBR (Google):** Estimates **actual bottleneck bandwidth and minimum RTT** directly instead of waiting for packet loss (huge speedup on YouTube/Google Cloud!).

---

## 4. What to Remember & Corporate Interview Q&A

- **Flow Control (`rwnd`)** = Protects **Receiver**; **Congestion Control (`cwnd`)** = Protects **Network**.
- **Slow Start** = Exponential ($2\times$ per RTT); **Congestion Avoidance** = Linear ($+1$ per RTT).
- **Timeout** drops `cwnd` to **1**; **3 Dup ACKs (TCP Reno)** halves `cwnd` to `ssthresh` (**Fast Recovery**).
- **Nagle's algorithm** batches tiny packets (disable via `TCP_NODELAY` for real-time apps).

**Q1. What is the difference between Flow Control and Congestion Control?**  
> **Answer:** **Flow control** prevents a fast sender from overflowing a slow receiver's memory buffer (controlled by receiver's advertised **`rwnd`**). **Congestion control** prevents senders from overloading intermediate routers and links on the Internet (controlled by sender's estimated **`cwnd`** based on packet loss/RTT). The sender obeys `min(cwnd, rwnd)`.

**Q2. Why does TCP Reno drop `cwnd` to half on 3 Duplicate ACKs, instead of dropping all the way to `1` like on a Timeout?**  
> **Answer:** Receiving **3 Duplicate ACKs** proves that packets *after* the lost packet are still arriving at the receiver—meaning the network isn't completely frozen, just slightly congested! Halving `cwnd` (**Fast Recovery**) avoids killing throughput unnecessarily, whereas a **Timeout** means total silence and severe congestion, requiring a full reset to `1`.

---

[← Previous: 01 — TCP Handshake & States](./01-TCP-Handshake-State.md) | [Next: 03 — UDP, RDT & QUIC →](./03-UDP-RDT-QUIC.md)
