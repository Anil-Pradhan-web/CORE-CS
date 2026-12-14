[← Previous: Chapter 11.2 — CSMA/CA & Cellular](../11-Wireless/02-CSMA-CA-Cellular.md) | [Next: 02 — Wireshark & Google.com Walkthrough →](./02-Wireshark-Debug.md)

# Chapter 12.1 — Essential Corporate Network CLI Commands

When you join a corporate company as an **SDE, Cloud/DevOps Engineer, or Network Engineer**, your laptop/SSH terminal is your superpower. Whenever an app fails (`"API is unreachable!"`), knowing these 8 commands makes you solve in 30 seconds what others guess for an hour!

---

## 1. Checking Your IP, Mask, Gateway & MAC

| OS | Command | What It Shows |
| :--- | :--- | :--- |
| **Windows** | `ipconfig /all` | IPv4/IPv6 address, Subnet Mask, Default Gateway, DNS Servers, **MAC Address**, DHCP Lease! |
| **Linux** | `ip addr` (or `ip a`) | Modern Linux replacement for `ifconfig` — shows interfaces, IPs, MACs. |
| **Linux / Mac** | `ifconfig` | Classic interface info (Mac built-in; Linux needs `net-tools`). |
| **Windows DHCP** | `ipconfig /release` then `ipconfig /renew` | Drops and grabs a fresh IP from DHCP. |
| **Windows DNS** | `ipconfig /flushdns` | Clears stale cached DNS entries! |

---

## 2. Testing Reachability (`ping`) — *The OSI Layer-by-Layer Ping Trick!*

`ping` sends **ICMP Echo Requests** and measures **RTT (ms)** and **Packet Loss %**.

### The Corporate Troubleshooting Order (Bottom-Up!):
Suppose a user says *"Internet is dead!"* Run these 4 pings in exact order:
1. **`ping 127.0.0.1`** → Tests **your own OS TCP/IP stack** (Loopback). Fails? OS driver/NIC problem!
2. **`ping <Your Own IP>`** (e.g., `192.168.1.25`) → Tests your **Network Card (NIC)**.
3. **`ping <Default Gateway IP>`** (e.g., `192.168.1.1`) → Tests **Local LAN / Wi-Fi / Switch**. Fails? Cable, Wi-Fi, or ARP issue!
4. **`ping 8.8.8.8`** → Tests **ISP / Public Internet IP routing**. Works? Then Internet IS UP!
5. **`ping google.com`** → Tests **DNS!** *(If `8.8.8.8` pings but `google.com` fails → **100% a DNS problem!**)*

---

## 3. Mapping the Path (`tracert` / `traceroute` / `mtr`)

Shows **every router hop** and latency between you and a destination (using the **TTL = 1, 2, 3... ICMP Time Exceeded** trick!).
- **Windows:** `tracert google.com`
- **Linux / Mac:** `traceroute google.com`
- **Pro Linux Tool (`mtr`):** Combines `ping` + `traceroute` live continuously (`mtr google.com`) to spot *which exact ISP router* is dropping packets!

> **Interview Trap:** If hop #5 shows `* * *`, does it mean Hop 5 is dead? **Not always!** Many corporate routers block outgoing ICMP Time Exceeded replies for security, yet hops #6, #7, and the destination succeed cleanly!

---

## 4. Debugging DNS (`nslookup` & `dig`)

- **Both OS (`nslookup`):**
  - `nslookup google.com` → Shows DNS server used and IPv4/IPv6 answers.
  - `nslookup -type=mx gmail.com` → Checks Email (`MX`) servers.
  - `nslookup google.com 1.1.1.1` → Tests a specific DNS server (`1.1.1.1`) instead of your ISP!
- **Linux / Mac Pro Tool (`dig`):**
  - `dig google.com` → Clean technical output (Query time, TTL, A/AAAA records).
  - `dig +trace google.com` → Watches the full **Root → TLD → Authoritative** lookup live!

---

## 5. Checking Open Ports & Active Connections (`ss` / `netstat`)

*"Is my Node/Java backend actually listening on Port `8080`? Why are sockets stuck in `CLOSE_WAIT`?"*

- **Linux (Modern, fastest):** `ss -tulnp`
  - `-t` = TCP, `-u` = UDP, `-l` = Listening sockets, `-n` = Numeric ports (don't resolve DNS), `-p` = Show Process PID/name!
- **Windows:** `netstat -ano` (shows active connections, `LISTENING`, `ESTABLISHED`, `TIME_WAIT`, `CLOSE_WAIT`, and Process ID).

---

## 6. Checking ARP Cache & Routing Table

- **ARP Table (`arp -a`):** Works on Windows, Linux, and Mac! Shows which `IP → MAC` mappings your laptop currently cached (`192.168.1.1 → aa-bb-cc-dd-ee-ff`).
- **Routing Table:**
  - **Windows:** `route print`
  - **Linux:** `ip route` (shows `default via 192.168.1.1 dev eth0`!).

---

## 7. Testing APIs & Specific TCP Ports (`curl`, `nc`, `telnet`)

Remember: **`ping` uses ICMP, NOT TCP!** A firewall might block `ping`, while Port `443` works—OR `ping` might succeed while your backend app on Port `5432` (PostgreSQL) is blocked!

- **`curl -v https://api.example.com`** → Prints full **DNS → TCP connect → TLS handshake → HTTP headers & status code**! Every backend/cloud developer uses `curl -v` daily!
- **`nc -zv 10.0.1.50 5432`** (Netcat on Linux/Mac) or **`Test-NetConnection 10.0.1.50 -Port 5432`** (PowerShell on Windows) → Instantly tests whether a specific **TCP port** is open through firewalls!

---

## 8. Quick Command Cheat Table

| Problem You Face | Command to Run |
| :--- | :--- |
| "What is my IP, Gateway & DNS?" | `ipconfig /all` (Win) / `ip a` + `ip route` (Linux) |
| "Is my website down or just DNS?" | `ping 8.8.8.8` vs `ping site.com`, `nslookup` / `dig` |
| "Where along the Internet are packets dropping?" | `tracert` (Win) / `traceroute` / `mtr` (Linux) |
| "Which app is hogging Port 8080 / leaking sockets?" | `netstat -ano` (Win) / `ss -tulnp` (Linux) |
| "Is Firewall blocking DB Port 5432?" | `nc -zv <IP> 5432` / `Test-NetConnection <IP> -Port 5432` |
| "Test HTTP status, headers & TLS?" | `curl -Iv https://example.com` |

---

## 9. Corporate Interview Q&A

**Q1. A backend developer says "I can `ping` the database server IP, so networking is fine, why can't my app connect to PostgreSQL on port 5432?"**  
> **Answer:** `ping` only verifies **Layer 3 ICMP** reachability! It does NOT test **Layer 4 TCP Port `5432`**. A Security Group, NACL, or local firewall could be blocking TCP `5432`, OR PostgreSQL crashed and isn't listening on `5432`. You should verify with **`nc -zv <db-ip> 5432`** (or `Test-NetConnection`) and check **`ss -tulnp`** on the DB server!

**Q2. You run `tracert` and see `* * *` at Hop 4, then normal latencies from Hop 5 to destination. Is Hop 4 broken?**  
> **Answer:** **No!** If Hop 5 and the destination respond cleanly, Hop 4 is forwarding packets fine—it simply has ICMP rate-limiting or a policy hiding its own `ICMP Time Exceeded` replies. Only if packets stop *at* Hop 4 and never reach Hop 5+ is there a break!

---

[← Previous: Chapter 11.2 — CSMA/CA & Cellular](../11-Wireless/02-CSMA-CA-Cellular.md) | [Next: 02 — Wireshark & Google.com Walkthrough →](./02-Wireshark-Debug.md)
