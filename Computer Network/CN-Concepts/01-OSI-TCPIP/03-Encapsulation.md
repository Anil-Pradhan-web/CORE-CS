[← Previous: 02 — TCP/IP Model](./02-TCPIP-Model.md) | [Next: Chapter 02.1 — Network Types →](../02-Topology/01-Network-Types.md)

# Chapter 01.3 — Encapsulation, Decapsulation & PDUs

## 1. The Big Picture

When you send a WhatsApp message `"Hi"`, your phone does NOT just shoot the letters `'H'` and `'i'` straight onto Wi-Fi. If it did, routers wouldn't know where `"Hi"` is going, which app should receive it, or whether it got corrupted on the way.

So as data travels **down** the sender's network stack (Layer 7 → Layer 1), each layer adds its own **control information (Header, and at Layer 2 also a Trailer)** around the data—just like putting a letter inside an envelope, then inside a shipping box, then putting a shipping barcode on the box.

- **Encapsulation (Sender side, Top → Bottom):** Adding headers/trailers at each layer.
- **Decapsulation (Receiver side, Bottom → Top):** Reading and removing headers/trailers at each layer until the clean original message reaches the destination app.

---

## 2. What is a PDU (Protocol Data Unit)?

A **PDU** is simply the technical name given to the data packet at a specific layer. As the data wraps more headers, its PDU name changes:

| Layer | PDU Name | What is Inside? |
| :--- | :--- | :--- |
| **Application (L7/L6/L5)** | **Data** (or Message) | Raw app payload (e.g., `GET /index.html HTTP/1.1`) |
| **Transport (L4)** | **Segment** (TCP) / **Datagram** (UDP) | `TCP/UDP Header` + `Data` |
| **Network (L3)** | **Packet** | `IP Header` + `Segment` |
| **Data Link (L2)** | **Frame** | `MAC Header` + `Packet` + `FCS Trailer` |
| **Physical (L1)** | **Bits** | Stream of `10110010...` electrical/light/radio signals |

---

## 3. Step-by-Step Visual Diagram (Encapsulation & Decapsulation)

```
SENDER (Your Laptop)                                     RECEIVER (Web Server)

[L7 App]        [      HTTP Data       ]                 [      HTTP Data       ]   (Read by Server)
                     |                                            ^
                     v  (Add Port: 443)                           |  (Strip TCP Header)
[L4 Transport]  [TCP Hdr][  HTTP Data  ]  == Segment ==>  [TCP Hdr][  HTTP Data  ]
                     |                                            ^
                     v  (Add IP: Src->Dst)                        |  (Strip IP Header)
[L3 Network]    [IP Hdr][TCP][HTTP Data]  == Packet  ==>  [IP Hdr][TCP][HTTP Data]
                     |                                            ^
                     v  (Add MAC + FCS)                           |  (Verify CRC, Strip L2)
[L2 Data Link]  [MAC][IP][TCP][Data][FCS] == Frame   ==>  [MAC][IP][TCP][Data][FCS]
                     |                                            ^
                     v  (Convert to Bits)                         |  (Read Signals -> Bits)
[L1 Physical]   101100101110101001011010  === Wire/WiFi ==> 101100101110101001011010
```

### Notice Something Crucial About What Changes Along the Path!
Suppose your laptop sends a packet to `google.com` via 10 routers in between:
1. **IP Header (Source IP & Dest IP):** Usually stays the **SAME** from your laptop all the way to Google's server *(except when NAT changes your private IP at your home/office router)*.
2. **MAC Header (Source MAC & Dest MAC):** **Changes at EVERY single hop!** Why? Because Layer 2 only talks to the *next directly connected device* (Laptop → Home Router → ISP Router 1 → ISP Router 2 → Server). Each router strips the old Layer 2 Frame header, looks at Layer 3 Dest IP, builds a **brand new Layer 2 Frame** with the next hop's MAC address, and forwards it!

```
[Your Laptop] ---------> [Router 1] ---------> [Router 2] ---------> [Google Server]
IP: You -> Google        IP: You -> Google     IP: You -> Google
MAC: You -> R1           MAC: R1 -> R2         MAC: R2 -> Google
```
*Remembering this single insight puts you ahead of 80% of freshers in networking interviews!*

---

## 4. What Does Each Layer's Header Contain?

- **TCP Header (L4):** Source Port (e.g. `54321`), Destination Port (`443`), Sequence Number, ACK Number, Flags (`SYN`, `ACK`, `FIN`), Window Size, Checksum.
- **IP Header (L3):** Source IP, Destination IP, **TTL** (Time to Live — prevents infinite loops), Protocol number (`6` = TCP, `17` = UDP), Header Checksum.
- **Ethernet Header + Trailer (L2):**
  - *Header:* Destination MAC, Source MAC, EtherType (`0x0800` = IPv4, `0x86DD` = IPv6).
  - *Trailer:* **FCS (Frame Check Sequence / CRC)** — the *only* layer that adds a **trailer** at the end! Why at the end? So the network card can compute the checksum on the fly as bytes stream in, and immediately match it when the last 4 bytes arrive!

---

## 5. Same-Layer vs Adjacent-Layer Interaction

- **Adjacent-Layer Interaction (Vertical):** On the same machine, Layer 4 hands a Segment down to Layer 3 and asks Layer 3 to deliver it.
- **Same-Layer Interaction (Horizontal / Peer-to-Peer):** Your laptop's Layer 4 TCP logic talks virtually to the server's Layer 4 TCP logic (reading Sequence numbers & ACKs). Even though bits physically travel down to Layer 1 and back up, TCP on both sides behaves as if it is talking directly to TCP on the other side!

---

## 6. Memory Tricks & What to Remember

1. **Encapsulation = Wrapping gifts (L7 → L1); Decapsulation = Unwrapping gifts (L1 → L7).**
2. **Only Layer 2 (Data Link) adds BOTH a Header AND a Trailer (FCS).** All other layers add only Headers.
3. **IP addresses stay end-to-end; MAC addresses change at every router hop.**
4. **PDU Order:** Data → Segment → Packet → Frame → Bits.

---

## 7. Corporate Interview Q&A

**Q1. Why does Data Link Layer have a Trailer (FCS) while IP and TCP only have Headers?**  
> **Answer:** Putting the error-checking code (FCS/CRC) in a **trailer at the end** lets the NIC calculate the CRC in hardware *while* the bits are arriving, and verify it the exact moment the frame finishes—making switching super fast without buffering the whole frame twice.

**Q2. When a Layer 2 Switch receives a frame, how high up the OSI stack does it decapsulate?**  
> **Answer:** Only up to **Layer 2**! It reads the Destination MAC address, looks up its MAC table, and forwards the frame—it never opens the IP or TCP headers. A **Router**, on the other hand, decapsulates up to **Layer 3** to read the Destination IP, updates TTL, re-encapsulates with new L2 MAC addresses, and forwards it.

---

[← Previous: 02 — TCP/IP Model](./02-TCPIP-Model.md) | [Next: Chapter 02.1 — Network Types →](../02-Topology/01-Network-Types.md)
