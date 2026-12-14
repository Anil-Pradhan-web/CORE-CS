[← Previous: 02 — Delays & Performance](./02-Delays-Performance.md) | [Next: Chapter 11.1 — Wi-Fi Standards →](../11-Wireless/01-WiFi-Standards.md)

# Chapter 10.3 — Error Detection & Correction (Parity, Checksum, CRC, Hamming)

Electrical interference, lightning, or wireless noise can flip a `0` to a `1` while bits travel on cables or air:
- **Single-Bit Error:** Only 1 bit flips.
- **Burst Error:** **2 or more consecutive bits** flip (much more common on real wires/Wi-Fi!).

We deal with errors in two ways:
1. **Error Detection:** Notice the frame got damaged and **drop / ask for retransmission** (Parity, Checksum, **CRC**).
2. **Error Correction (FEC — Forward Error Correction):** Not only detect the error, **fix the flipped bit automatically** without retransmission (**Hamming Code**).

---

## 1. Parity Check (Simplest Error Detection)

Adds **1 extra redundant bit** (`Parity Bit`) so the total count of `1`s is Even (**Even Parity**) or Odd (**Odd Parity**).

- *Example (Even Parity):* Data = `1011001` (has four `1`s — already even!) → Parity bit = `0` → Send `10110010`.
- **Huge Weakness:** Only catches an **ODD number of bit flips** (1, 3, 5 bits). If **2 bits flip**, total `1`s stays even → **Passes silently undetected!** (50% failure rate on random burst errors).

*(2D Parity arranges bits in a matrix with row & column parity bits—catches all 1, 2, 3-bit errors, fails on specific 4-bit rectangle errors.)*

---

## 2. Internet Checksum *(Used in IPv4, TCP, UDP)*

Super fast in CPU software:
- **Sender:** Chops data into **16-bit chunks**, adds them together using **1's complement binary arithmetic** (wrap any carry bit around and add it!), then **flips all bits (`1`s complement)** to create the Checksum.
- **Receiver:** Adds all 16-bit chunks **including the Checksum**. If result is all `1`s (`1111111111111111`), **accept**; otherwise **drop**!
- *(Weakness: Lighter/weaker than CRC, which is why Layer 2 Ethernet uses stronger CRC while Layer 3/4 use fast Checksums).*

---

## 3. CRC — Cyclic Redundancy Check *(Gold Standard in Ethernet & Wi-Fi!)*

**CRC** sits inside the **4-byte FCS Trailer** of every Ethernet frame because it catches **100% of single-bit, double-bit, odd-bit, and burst errors** up to the generator length, and is blazingly fast in hardware!

CRC uses **Modulo-2 Binary Division** (which is just **XOR (`⊕`) without carries or borrows**: same bits = `0`, different bits = `1`).

### Step-by-Step Solved Example of CRC!
- **Data ($D$):** `101101`
- **Generator Polynomial ($G$):** $x^3 + x + 1 \rightarrow$ **`1011`** (4 bits, degree $r = 3$)

**Step 1 — Append $r = 3$ zeros** (one less than generator length) to Data:
- Padded Data = `101101` + `000` = **`101101000`**

**Step 2 — Divide (XOR) by `1011`:**
```
            100110
          +----------
    1011  | 101101000
          ^ 1011       <-- First bit is 1 -> XOR with 1011
            ----
            000001000  <-- Drop leading zeros, bring down bits until 4 bits: 1000
               ^ 1011  <-- Wait: leading 1 starts at bit 6 (`1000`? Let's align cleanly!)
```
Let's trace bit-by-bit carefully so you never make a mistake in exams:
1. Start with `1011` (`1011 ⊕ 1011 = 0000`).
2. Next bits brought down: `0`, `1`, `0`, `0` → First `1` forms `1000`.
3. `1000 ⊕ 1011 = 0011`. Bring down last `0` → `0110`? Wait: let's track exact index positions of `101101000` (9 bits):
   - Index 0..3: `1011` ⊕ `1011` = `0000`
   - Bring down index 4 (`0`) → `0000` (leading `0`, quotient `0`)
   - Bring down index 5 (`1`) → `0001` (leading `0`, quotient `0`)
   - Bring down index 6 (`0`) → `0010` (leading `0`, quotient `0`)
   - Bring down index 7 (`0`) → `0100` (leading `0`, quotient `0`)
   - Bring down index 8 (`0`) → `1000` (leading **`1`**! XOR with `1011`: `1000 ⊕ 1011 = 0011`)
   - Last 3 bits (Remainder = **CRC**) = **`011`**!

**Step 3 — Transmitted Frame:**
Replace the 3 appended zeros with the CRC remainder **`011`**:
- **Sent Codeword:** `101101` + `011` = **`101101011`**

**Step 4 — At Receiver:**
Divide received **`101101011`** by the same generator **`1011`**:
- **Remainder = `000`** → **No Error! Accept!**
- **Remainder ≠ `000`** → **Error detected! Drop frame!**

*(Quick verification of our codeword: `101101011`: indices 0..3 `1011⊕1011=0000`, bring down `0,1,0,1,1` → `1011⊕1011=000`! Exact remainder `000`!)*

---

## 4. Hamming Code *(Error Detection AND Single-Bit Correction!)*

Invented by Richard Hamming—instead of dropping and retransmitting, **Hamming Code mathematically locates the exact broken bit and flips it back!** (Used in ECC server RAM, satellites, and space probes).

### Formula for Number of Parity Bits ($r$)
Given $m$ data bits, find smallest $r$ such that:
$$2^r \ge m + r + 1$$
- For **$m = 4$ data bits**: try $r = 3 \rightarrow 2^3 = 8 \ge 4 + 3 + 1 = 8$ ✅ → Total **$7$-bit Hamming Code `(7,4)`**.

### Where Do Parity Bits Sit?
Parity bits sit strictly at **Powers of 2**: Positions **`1, 2, 4, 8, 16...`**
Data bits fill all remaining spots (**`3, 5, 6, 7...`**).

### Step-by-Step Solved Example (`(7,4)` Even Parity)
Suppose **Data = `1011`** (mapped left-to-right or bit positions `7, 6, 5, 3` — let's label positions `1` to `7` left-to-right for super clarity: `P1, P2, D3, P4, D5, D6, D7`):
- Place `D3=1, D5=0, D6=1, D7=1` → `[ P1, P2, 1, P4, 0, 1, 1 ]`

**Which bits does each Parity Bit check?** *(Look at binary of position `1..7`!)*
- **`P1`** (binary ends in `...1`) checks positions **`1, 3, 5, 7`**: `(P1, 1, 0, 1)` → two `1`s (even) → **`P1 = 0`**
- **`P2`** (binary has `1` in 2nd place) checks **`2, 3, 6, 7`**: `(P2, 1, 1, 1)` → three `1`s (odd) → **`P2 = 1`**
- **`P4`** (binary has `1` in 4s place) checks **`4, 5, 6, 7`**: `(P4, 0, 1, 1)` → two `1`s (even) → **`P4 = 0`**

**Transmitted 7-bit Hamming Codeword:** **`0 1 1 0 0 1 1`**

### Watch the Magic When a Bit Flips!
Suppose **Position 5** flips (`0` → `1`), so receiver gets **`0 1 1 0 1 1 1`**:
- Check `P1` (`1,3,5,7` = `0,1,1,1`): three `1`s (ODD = **Error `1`**)
- Check `P2` (`2,3,6,7` = `1,1,1,1`): four `1`s (EVEN = **OK `0`**)
- Check `P4` (`4,5,6,7` = `0,1,1,1`): three `1`s (ODD = **Error `1`**)

Read the error bits in reverse **`P4 P2 P1` = `1 0 1` in binary = Decimal `5`!!**  
The receiver instantly flips **Position 5** back (`1` → `0`) and recovers the exact original data with **zero retransmission**!

### Hamming Distance ($d_{\min}$) Rule (Quick Exam Fact!)
- To **detect** up to $d$ bit errors: need $d_{\min} \ge d + 1$.
- To **correct** up to $t$ bit errors: need $d_{\min} \ge 2t + 1$ (e.g., $d_{\min} = 3$ detects 2 errors OR corrects 1 error).

---

## 5. What to Remember & Corporate Interview Q&A

- **Parity:** Cheap, misses 2-bit flips.
- **Checksum:** Fast software sum (`IP`, `TCP`, `UDP`).
- **CRC:** Modulo-2 XOR division, catches **burst errors**, used in **Ethernet FCS**.
- **Hamming Code:** Parity at **powers of 2 (`1,2,4,8...`)**, $2^r \ge m+r+1$, **corrects** 1-bit errors automatically.

**Q1. Why does Ethernet use CRC instead of a simple Parity Check or Checksum?**  
> **Answer:** On physical cables, electrical noise almost always causes **burst errors** (multiple consecutive flipped bits), which easily fool simple parity bits or addition checksums. **CRC** treats the frame as a polynomial and detects 100% of single, double, odd, and burst errors up to the generator length—while computing effortlessly in hardware shift registers.

**Q2. What is the difference between Error Detection and Error Correction, and where is each preferred?**  
> **Answer:** **Error Detection (CRC)** only detects corrupted packets and drops/retransmits them—best on low-error wired links like Ethernet/Fiber because adding correction bits wastes bandwidth. **Error Correction (FEC / Hamming)** fixes bit flips directly without waiting for round-trip retransmissions—essential on **noisy satellite/deep-space links and 5G wireless** where retransmission RTT is huge or impossible!

---

[← Previous: 02 — Delays & Performance](./02-Delays-Performance.md) | [Next: Chapter 11.1 — Wi-Fi Standards →](../11-Wireless/01-WiFi-Standards.md)
