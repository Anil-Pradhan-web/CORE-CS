[← Previous: Chapter 09.3 — UDP, RDT & QUIC](../09-Transport/03-UDP-RDT-QUIC.md) | [Next: 02 — Delays & Performance →](./02-Delays-Performance.md)

# Chapter 10.1 — Signals, Line Coding & Multiplexing

## 1. Bandwidth, Bit Rate, Baud Rate & Channel Capacity

### 1. Bandwidth (Two Different Meanings!)
- **Bandwidth in Hertz (Analog Physics):** Width of the frequency range a cable/radio channel can pass (e.g., `20 MHz` Wi-Fi channel).
- **Bandwidth in Bits per Second (Networking/Internet):** Maximum data rate a link can carry (e.g., `100 Mbps`, `1 Gbps`).

### 2. Bit Rate vs Baud Rate (Common Exam Question!)
- **Bit Rate:** Number of **bits** sent per second (`bps`).
- **Baud Rate (Signal Rate):** Number of **signal level changes (symbols)** per second.
- If 1 signal pulse carries $n$ bits (e.g., 4 voltage levels encode 2 bits each: `00, 01, 10, 11`):
  $$\text{Bit Rate} = \text{Baud Rate} \times \log_2(L)$$
  *(where $L$ = number of distinct signal levels).*

### 3. Maximum Channel Capacity (Nyquist & Shannon)
1. **Nyquist Theorem (Noiseless Ideal Channel):**
   $$C = 2 B \log_2(L) \text{ bps}$$
   *(Depends on Bandwidth $B$ in Hz and number of signal levels $L$.)*
2. **Shannon-Hartley Theorem (Real Noisy Channel):**
   $$C = B \log_2(1 + \text{SNR}) \text{ bps}$$
   *(Notice: **SNR** is linear Signal-to-Noise Ratio! If given in decibels: $\text{SNR}_{\text{dB}} = 10 \log_{10}(\text{SNR})$.)*

---

## 2. Line Coding (Converting Bits `0/1` Into Voltage Signals)

How do you send `1011001` down a copper wire? You must turn binary bits into electrical voltages (**Line Coding**).

### Problems With Naive Encoding
If you just say `1 = +5V` and `0 = 0V` (**Unipolar NRZ**):
1. **Long run of zeros (`00000000`):** Receiver's clock loses sync—is that seven zeros or eight zeros?!
2. **DC Component:** Voltage stays stuck high/low too long, wasting power and failing to cross transformers.

### Standard Line Coding Schemes You Must Know

| Scheme | How `0` and `1` Are Drawn | Self-Clocking? | Used Where |
| :--- | :--- | :---: | :--- |
| **NRZ-L** (Non-Return-to-Zero Level) | `0` = +V, `1` = -V | No (long runs lose sync!) | Simple serial links |
| **NRZ-I** (Inverted) | `1` = **invert** voltage, `0` = no change | Better for `1`s, fails on `0`s | USB (with bit stuffing) |
| **AMI** (Alternate Mark Inversion) | `0` = 0V, `1` = alternates `+V, -V, +V...` | Partial | Old T1/E1 lines |
| **Manchester** | Transition **in the middle of EVERY bit**! (`0` = High→Low, `1` = Low→High in IEEE 802.3) | **YES! Perfect sync!** | **Classic 10 Mbps Ethernet** |
| **Differential Manchester** | Mid-bit transition always for clock; bit start flips for `0`, stays same for `1` | **YES! Noise immune** | Token Ring (`802.5`) |

> **Exam Key Point:** Why does **Manchester Encoding** require **double the Baud Rate** (`Baud = 2 × Bit Rate`)? Because every single bit has up to **2 voltage transitions** (a mid-bit clock transition + potential edge transition) — giving only **50% bandwidth efficiency** in exchange for rock-solid clock sync!

*(Modern Gigabit Ethernet uses **4B/5B** or **8B/10B** block coding + **PAM-5** to keep clock sync without losing 50% efficiency!)*

---

## 3. Multiplexing (Sharing One Expensive Pipe Among Many Users!)

Sending only 1 phone call on a thick fiber-optic ocean cable would waste 99.99% capacity! **Multiplexing** combines multiple signals into **one shared physical medium** (**MUX** combines at sender, **DEMUX** separates at receiver).

```
User 1 ---\                        /---> User 1
User 2 ----+---> [ MUX ] ===Link===> [ DEMUX ] ---> User 2
User 3 ---/                        \---> User 3
```

### The 4 Types of Multiplexing

| Type | Full Form | What Is Divided? | Real-Life Analogy | Real-World Use |
| :--- | :--- | :--- | :--- | :--- |
| **FDM** | **Frequency** Division Multiplexing | **Frequency Spectrum** (Analog) | Multiple FM radio stations (`93.5`, `98.3`, `104 MHz`) flying together in air! | Radio, Cable TV, DSL |
| **TDM** | **Time** Division Multiplexing | **Time Slots** (Digital) | One narrow bridge where Car 1 crosses for 1 sec, Car 2 for 1 sec, Car 3 for 1 sec. | Cellular GSM, T1/SONET. *(Statistical TDM skips empty slots to save waste!)* |
| **WDM / DWDM** | **Wavelength** Division Multiplexing | **Light Colors / Wavelengths** (Fiber!) | Shooting **Red, Blue, Green, Violet laser beams** down the same glass fiber at once without mixing! | **Undersea Internet Fiber Cables** (100+ Tbps!) |
| **CDM / CDMA** | **Code** Division Multiple Access | **Unique Orthogonal Codes** | Everyone in a room talks at the same time, each pair in a completely different language! | 3G Cellular, GPS |

---

## 4. What to Remember & Corporate Interview Q&A

- **Baud Rate** = symbol/signal changes per sec; **Bit Rate** = bits per sec.
- **Manchester Encoding** puts a transition in the middle of **every bit** (self-clocking, `Baud = 2 × Bit Rate`).
- **FDM** = Split frequency; **TDM** = Split time; **WDM** = Split laser light colors in fiber optics; **CDMA** = Split by math codes.

**Q1. Why does Manchester Encoding solve clock drift, and what is its trade-off?**  
> **Answer:** Because Manchester guarantees a **voltage transition right in the middle of every single bit**, the receiver's clock stays continuously synchronized even during long streams of `000000` or `111111`, and it eliminates DC bias. The trade-off is requiring **twice the signal rate (2× bandwidth)** compared to NRZ.

**Q2. How do ISPs send Terabits per second over a single hair-thin optical fiber cable across oceans?**  
> **Answer:** Using **DWDM (Dense Wavelength Division Multiplexing)**. Instead of sending just one infrared laser beam, DWDM sends **80–160+ different wavelengths (colors) of laser light** simultaneously down the exact same strand of single-mode glass fiber, each carrying 100G–400G independently!

---

[← Previous: Chapter 09.3 — UDP, RDT & QUIC](../09-Transport/03-UDP-RDT-QUIC.md) | [Next: 02 — Delays & Performance →](./02-Delays-Performance.md)
