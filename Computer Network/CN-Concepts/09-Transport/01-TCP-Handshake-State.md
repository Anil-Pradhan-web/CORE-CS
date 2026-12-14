[← Previous: Chapter 08.3 — OSPF, RIP, BGP & FHRP](../08-Routing-Switching/03-OSPF-RIP-BGP.md) | [Next: 02 — Flow & Congestion Control →](./02-Flow-Congestion.md)

# Chapter 09.1 — TCP 3-Way Handshake, 4-Way Close & States

*(Corporate SDE, Backend & Cloud interviews LOVE Chapter 09—almost every tech interview tests TCP!)*

---

## 1. The TCP Header (20 Bytes Minimum)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Data  |           |U|A|P|R|S|F|                               |
|Offset | Reserved  |R|C|S|S|Y|I|            Window             |
|       |           |G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Key Fields You Must Know
- **Source & Destination Port (16 bits each):** Identifies sender and receiver apps.
- **Sequence Number (32 bits):** Tracks the **byte number** of the first data byte in this segment (so out-of-order segments can be reassembled!).
- **Acknowledgment Number (32 bits):** Tells the sender **"I received everything up to $X-1$; send byte $X$ next!"** *(Cumulative ACK)*.
- **Control Flags (6 main bits):**
  - **`SYN`** (Synchronize): Start a connection and synchronize initial sequence numbers.
  - **`ACK`** (Acknowledgment): Confirms received bytes / flags.
  - **`FIN`** (Finish): Cleanly close my sending side of the connection.
  - **`RST`** (Reset): Immediately abort/kill a broken or rejected connection!
  - **`PSH`** (Push): Hand data immediately to the app without waiting for buffer to fill.
  - **`URG`** (Urgent): Marks urgent out-of-band data (rarely used).
- **Window Size (16 bits):** Receiver's available buffer space (**`rwnd`**) for **Flow Control**.

---

## 2. The TCP 3-Way Handshake (Connection Setup)

Before sending even 1 byte of HTTP data, Client and Server agree on starting **Initial Sequence Numbers (ISNs)**:

```
  CLIENT (e.g., seq=100)                           SERVER (e.g., seq=500)
     |                                                      |
     |--- 1. SYN (seq=100) ------------------------------>  |  [Server goes SYN-RCVD]
     |       "Hi, want to connect! My seq starts at 100."   |
     |                                                      |
     |<-- 2. SYN + ACK (seq=500, ack=101) ----------------  |  [Client goes ESTABLISHED]
     |       "Got 100 (expect 101 next)! My seq starts 500."|
     |                                                      |
     |--- 3. ACK (seq=101, ack=501) --------------------->  |  [Server goes ESTABLISHED]
     |       "Got your 500 (expect 501)! Let's send data!"  |
```

### Notice the Math!
Even though `SYN` carries 0 bytes of app data, **`SYN` (and `FIN`) consume 1 Sequence Number!**
- Client sends `SYN, seq = 100` → Server acknowledges with `ack = 101`.
- Server sends `SYN, seq = 500` → Client acknowledges with `ack = 501`.

### Classic Interview Question: Why a 3-Way Handshake Instead of 2-Way?
1. **Mutual Verification (Two-way synchronization):** Both sides must prove they can send AND receive, and both must confirm each other's **random Initial Sequence Number (ISN)**! With only 2 messages, the server wouldn't know if the client actually received the server's ISN!
2. **Prevents Old Delayed Duplicate Connections:** If an old delayed `SYN` packet from 5 minutes ago suddenly wakes up on the network and reaches the server, a 2-way server would blindly allocate memory and stay stuck open—whereas in 3-way, the client rejects the unexpected `SYN-ACK` with `RST`!

*(Security link: **SYN Flood Attack** happens when an attacker sends millions of fake `SYN`s and never sends Step 3 `ACK`, filling the server's `SYN-RCVD` queue! Mitigated with **SYN Cookies**).*

---

## 3. TCP 4-Way Termination (Connection Close)

Because TCP is **Full-Duplex** (both sides can send data independently), **each direction must be closed separately** — requiring **4 packets** (2 per direction):

```
  CLIENT (Active Closer)                         SERVER (Passive Closer)
     |                                                      |
     |--- 1. FIN (seq=x) -------------------------------->  |  Client done sending
     |                                   [Server: CLOSE_WAIT]
     |<-- 2. ACK (ack=x+1) -------------------------------  |  Server says "OK, wait..."
     |   [Client: FIN_WAIT_2]       (Server finishes sending any remaining data!)
     |                                                      |
     |<-- 3. FIN (seq=y) ---------------------------------  |  Server also done sending
     |   [Client: TIME_WAIT]             [Server: LAST_ACK] |
     |--- 4. ACK (ack=y+1) ------------------------------>  |
     |   (Waits 2*MSL, then CLOSED)       [Server: CLOSED]  |
```

*(Note: If the server has no extra data to send, Steps 2 & 3 can sometimes merge into one `FIN+ACK` packet making it 3 packets—but logically TCP termination is 4-way!)*

---

## 4. Famous TCP States & Why `TIME_WAIT` Exists (Interview Goldmine!)

Know these key states you see when running `netstat` or `ss`:
- **`LISTEN`:** Server waiting on a port (`80`/`443`) for incoming `SYN`s.
- **`SYN_SENT` / `SYN_RCVD`:** Handshake in progress.
- **`ESTABLISHED`:** Active live connection transferring data!
- **`CLOSE_WAIT`:** Remote side sent `FIN`, local app hasn't closed its socket yet! *(Bug alert in backend apps: hundreds of `CLOSE_WAIT` sockets = developer forgot `.close()` in code, causing a socket leak!)*
- **`TIME_WAIT`:** Active closer waits **2 × MSL (Maximum Segment Lifetime, usually 60–120 seconds)** after sending the final `ACK` before totally freeing the port!

### Why Does `TIME_WAIT` Exist? (2 Reasons — Memorize!)
1. **Reliable Final `ACK` Delivery:** What if the client's final Step 4 `ACK` got lost? The server will retransmit its Step 3 `FIN`! Waiting in `TIME_WAIT` ensures the client is still alive to resend that `ACK` so the server can cleanly close.
2. **Kill Stray Old Packets ("Wandering Duplicates"):** Ensures any delayed old packets from that connection die out on the Internet before a brand-new connection reuses the exact same `(IP, Port)` pair!

---

## 5. What to Remember & Corporate Interview Q&A

- **TCP Header** = 20 bytes minimum; `SYN` & `FIN` each consume **1 Sequence Number**.
- **3-Way Handshake:** `SYN → SYN-ACK → ACK` (syncs ISNs both ways).
- **4-Way Close:** `FIN → ACK`, `FIN → ACK` (full-duplex requires closing both directions).
- **`CLOSE_WAIT` spike in prod** = memory/socket leak in your code!
- **`TIME_WAIT` (`2*MSL`)** = lets final `ACK` resend if lost + drains stale packets.

**Q1. Why is `ISN` (Initial Sequence Number) chosen randomly instead of starting from `0` or `1`?**  
> **Answer:** Two reasons: (1) **Security** — if ISNs always started at `0`, attackers could easily guess sequence numbers and inject fake packets (**TCP Hijacking**). (2) **Safety** — prevents stray delayed packets from a previous crashed connection on the same port from accidentally matching valid sequence numbers!

**Q2. On a production backend server, `netstat` shows thousands of sockets stuck in `CLOSE_WAIT`. What does that tell you?**  
> **Answer:** `CLOSE_WAIT` means the remote client already sent `FIN` and closed its side, and our OS sent `ACK`, **but our backend application code hasn't called `socket.close()` yet**. It's an application-level connection leak (e.g., forgetting to close HTTP clients or DB connections in a `finally` block)!

---

[← Previous: Chapter 08.3 — OSPF, RIP, BGP & FHRP](../08-Routing-Switching/03-OSPF-RIP-BGP.md) | [Next: 02 — Flow & Congestion Control →](./02-Flow-Congestion.md)
