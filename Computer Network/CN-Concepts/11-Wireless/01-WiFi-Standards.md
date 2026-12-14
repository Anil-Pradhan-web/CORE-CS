[← Previous: Chapter 10.3 — Error Control](../10-Physical-Delays/03-Error-Control.md) | [Next: 02 — CSMA/CA & Cellular →](./02-CSMA-CA-Cellular.md)

# Chapter 11.1 — Wi-Fi Standards (`802.11`), Frequency Bands & Channels

## 1. Wi-Fi Standards (`IEEE 802.11`)

While wired Ethernet is **`IEEE 802.3`**, wireless Wi-Fi is **`IEEE 802.11`**. Over the years, the Wi-Fi Alliance gave complex codes simpler consumer names (`Wi-Fi 4`, `5`, `6`, `7`).

| Standard | Consumer Name | Frequency Band(s) | Max Theoretical Speed | Key Feature |
| :--- | :--- | :--- | :--- | :--- |
| `802.11b` | — | 2.4 GHz | 11 Mbps | Legacy slow Wi-Fi |
| `802.11a` | — | 5 GHz | 54 Mbps | Shorter range |
| `802.11g` | — | 2.4 GHz | 54 Mbps | Better 2.4 GHz |
| **`802.11n`** | **Wi-Fi 4** | 2.4 & 5 GHz | ~600 Mbps | Introduced **MIMO** (multiple antennas) & channel bonding |
| **`802.11ac`** | **Wi-Fi 5** | **5 GHz only** | ~3.5–6.9 Gbps | MU-MIMO (download to multiple devices at once), wider channels |
| **`802.11ax`** | **Wi-Fi 6 / 6E** | 2.4, 5 & **6 GHz (6E)** | ~9.6 Gbps | **OFDMA** (great in crowded stadiums/offices!), Target Wake Time (IoT battery saving) |
| **`802.11be`** | **Wi-Fi 7** | 2.4, 5 & 6 GHz | ~46 Gbps | **MLO** (Multi-Link Operation — connect 5 + 6 GHz simultaneously!), 320 MHz channels |

---

## 2. 2.4 GHz vs 5 GHz vs 6 GHz *(Classic Practical Question!)*

Physics rule of radio waves: **Lower frequency = travels farther & passes through brick walls better, slower speed. Higher frequency = super fast, blocked easily by concrete walls!**

| Feature | **2.4 GHz** | **5 GHz** | **6 GHz** *(Wi-Fi 6E/7)* |
| :--- | :--- | :--- | :--- |
| **Range & Wall Penetration** | **Best** (reaches far rooms) | Medium (drops behind thick walls) | Shortest (best in same room/open hall) |
| **Speed / Capacity** | Slower | **Much Faster** | **Fastest** |
| **Interference** | **Very High** (microwaves, Bluetooth, neighbors!) | Low | **Ultra Clean** (zero legacy devices) |
| **Non-Overlapping Channels** | **ONLY 3 (`1, 6, 11`)!** | **Many** (20+ non-overlapping channels) | **Massive** (up to 59 channels!) |

### Why Channels `1, 6, and 11` Matter in 2.4 GHz!
In 2.4 GHz, each Wi-Fi channel is 20–22 MHz wide, while centers are only 5 MHz apart! So Channel 2 overlaps Channels 1 and 3, creating terrible co-channel interference. **Only Channels `1`, `6`, and `11` do NOT overlap each other**—corporate Wi-Fi planners alternate APs strictly on `1, 6, 11`!

### Channel Width Trade-off (`20 vs 40 vs 80 vs 160 MHz`)
- **Wider channel (`80/160 MHz`):** Like a wider 8-lane highway—faster speeds for 1 laptop, *but* overlaps more neighbors!
- **Narrower channel (`20/40 MHz`):** Corporate offices with 50 Access Points use `20` or `40 MHz` on 5 GHz so nearby APs don't interfere with each other!

---

## 3. Core Wi-Fi Architecture Terms

1. **SSID (Service Set Identifier):** The human-readable Wi-Fi name you click (`IIT-Campus-WiFi`, `Home-5G`).
2. **BSSID:** The actual **48-bit MAC Address of a specific Access Point's radio**! *(In a corporate office with 30 ceiling APs all broadcasting the same SSID `"CorpNet"`, each AP has a unique BSSID so your laptop roams silently from AP1 to AP2 as you walk down the hall!)*
3. **Infrastructure Mode vs Ad-Hoc Mode:**
   - **Infrastructure:** Devices connect through a central **Access Point (AP)** bridged to the wired switch/router (99% of Wi-Fi).
   - **Ad-Hoc (IBSS / Wi-Fi Direct):** Two laptops/phones connect directly device-to-device with zero router/AP (e.g., AirDrop / screen casting).
4. **Omni-directional vs Directional Antennas:**
   - **Omni:** Radiates 360° in all directions (ceiling AP inside an office).
   - **Directional (Yagi / Dish):** Focuses beam in one direction to bridge two buildings 5 km apart!

---

## 4. What to Remember & Corporate Interview Q&A

- **802.11n** = Wi-Fi 4, **802.11ac** = Wi-Fi 5 (5 GHz), **802.11ax** = Wi-Fi 6/6E, **802.11be** = Wi-Fi 7.
- **2.4 GHz** = longer range, crowded, **only 3 non-overlapping channels (`1, 6, 11`)**.
- **5 GHz** = faster, shorter range, many clean channels.
- **SSID** = Network name; **BSSID** = AP's radio MAC address.

**Q1. On your home dual-band router, why should your smart doorbell outside use 2.4 GHz while your laptop in the bedroom uses 5 GHz?**  
> **Answer:** **2.4 GHz** travels farther and penetrates brick walls/doors much better (and a doorbell needs tiny bandwidth). **5 GHz** offers much higher speeds and far less interference from Bluetooth/neighbor routers for video calls and streaming on your laptop!

**Q2. In a corporate office with 20 Access Points all sharing the same Wi-Fi name (`Corp-WiFi`), how does your laptop avoid connecting to the weak AP down the hall?**  
> **Answer:** Every AP broadcasts the same **SSID** (`Corp-WiFi`), *but* has a distinct **BSSID** (radio MAC) and sits on different non-overlapping channels (`1/6/11` or separate 5 GHz channels). The laptop measures signal strength (**RSSI**) per BSSID and roams automatically to the closest AP!

---

[← Previous: Chapter 10.3 — Error Control](../10-Physical-Delays/03-Error-Control.md) | [Next: 02 — CSMA/CA & Cellular →](./02-CSMA-CA-Cellular.md)
