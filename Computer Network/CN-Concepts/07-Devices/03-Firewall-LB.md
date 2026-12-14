[← Previous: 02 — L3 Devices & Gateways](./02-L3-Gateways.md) | [Next: Chapter 08.1 — VLAN, STP & LACP →](../08-Routing-Switching/01-VLAN-STP-LACP.md)

# Chapter 07.3 — Firewalls, IDS/IPS, Proxies & Load Balancers

In modern corporate production systems (Flipkart, Amazon, TCS, startups), traffic doesn't go straight from the Internet to your backend server. It passes through **edge security & scaling appliances**!

---

## 1. Firewall — *"The Security Guard at the Gate"*

A **Firewall** monitors incoming and outgoing traffic and **Allows or Blocks** packets based on security rules (IPs, Ports, Protocols, or Applications). *(Deep attack/rule configs will be in `CN-Secuirity`, here is the core networking view!)*

### Evolution of Firewalls (3 Generations)
1. **Stateless Packet-Filtering Firewall (L3/L4):** Checks each packet individually against an ACL (`Source IP`, `Dest IP`, `Port`). Fast, *but* doesn't remember active connections!
2. **Stateful Inspection Firewall (L3/L4):** Tracks active connection states in a **State Table** (knows whether an incoming packet is a valid reply to your outgoing request!).
3. **Next-Generation Firewall — NGFW (L7 Application-Aware):** Reads deep inside Layer 7! Can allow `https://youtube.com` for marketing while blocking file uploads, inspects encrypted TLS traffic, and integrates IPS & malware blocking.

---

## 2. IDS vs IPS *(Classic Interview Comparison!)*

- **IDS (Intrusion Detection System) — *"CCTV Alarm"*:**
  - Sits **out-of-band (passive copy of traffic via SPAN/Port Mirroring)**.
  - **Detects & Alerts** admins if an attack (SQL injection, port scan) happens—**does NOT block** packets itself!
- **IPS (Intrusion Prevention System) — *"Armed Bouncer"*:**
  - Sits **in-line** directly in the traffic path (`Router → IPS → Internal Network`).
  - **Detects AND actively drops/blocks** malicious packets in real time!

| Feature | IDS (Detection) | IPS (Prevention) |
| :--- | :--- | :--- |
| **Placement** | Out-of-band (Passive copy) | **In-line** (Traffic flows through it) |
| **Action** | Alerts & logs only | **Actively drops/blocks attacks** |
| **Risk if It Fails** | Zero outage (just misses alerts) | Can cause network outage or block legitimate users (false positives!) |

---

## 3. Forward Proxy vs Reverse Proxy *(SDE & System Design Favorite!)*

Both act as a middleman (`Proxy`), **but on opposite sides of the connection!**

### A. Forward Proxy — *"Protects & Hides the CLIENTS"*
Sits in front of **users** (inside a college or company office) before they go to the Internet.

```
[ Employee Laptop ] ---> [ Forward Proxy ] ---> [ Public Internet (Google, YouTube) ]
                         (Hides client IP,
                          blocks sites, caches)
```
- **Why companies use it:** Block distracting/malicious sites (`instagram.com`), log employee web traffic, cache common downloads, hide client IPs.

### B. Reverse Proxy — *"Protects & Scales the SERVERS"*
Sits in front of **backend web servers** (receiving requests from unknown public users).

```
[ Public Internet Users ] ---> [ Reverse Proxy (Nginx / Cloudflare) ] ---> [ Backend Server 1 ]
                               (Hides backend IPs, SSL termination,     ---> [ Backend Server 2 ]
                                caching, compression, load balancing)
```
- **Why companies use it (`Nginx`, `HAProxy`, `Envoy`, `Cloudflare`):**
  1. **Security:** Hackers never see real backend server IPs!
  2. **SSL/TLS Termination:** Decrypts HTTPS at the edge so backend apps stay fast.
  3. **Caching & Compression:** Serves cached static responses and `gzip`s data.
  4. **Load Balancing & Routing:** Sends `/api/*` to Java servers and `/static/*` to Node/S3!

> **Memory Trick:**  
> - **Forward Proxy** stands in front of **Clients** (*Clients don't talk directly to Internet*).  
> - **Reverse Proxy** stands in front of **Servers** (*Internet doesn't talk directly to Servers*).

---

## 4. Load Balancer (L4 vs L7)

When 1 server cannot handle 100,000 users per second, you put 10 servers behind a **Load Balancer (LB)** that spreads traffic smartly and skips crashed servers (**Health Checks**).

### Layer 4 Load Balancer (Transport Layer)
- Looks only at **IP Address + TCP/UDP Port** (does NOT open HTTP headers or decrypt HTTPS!).
- **Pros:** Blazingly fast, low CPU usage, handles millions of connections/sec (e.g., AWS NLB).
- **Cons:** Cannot route based on URL path (`/video` vs `/login`) or cookies!

### Layer 7 Load Balancer (Application Layer)
- Terminates TCP/TLS and reads **HTTP URLs, Headers, Cookies, and JSON paths**!
- **Pros:** Smart routing (`/api` → Microservice A, `/images` → Microservice B), sticky sessions via cookies, WAF integration (e.g., AWS ALB, Nginx).
- **Cons:** Slightly higher latency & CPU overhead than L4.

### Common Load Balancing Algorithms
1. **Round Robin:** Server 1 → Server 2 → Server 3 → repeat.
2. **Weighted Round Robin:** Stronger server gets 70% traffic, weaker server gets 30%.
3. **Least Connections:** Sends new user to whichever server currently has the fewest active users (great for long video/DB calls!).
4. **IP Hash:** Hashes client IP so the same user always lands on the same server (session persistence).

---

## 5. What to Remember & Corporate Interview Q&A

- **Stateful Firewall** remembers active sessions; **NGFW** inspects Layer 7 apps.
- **IDS** = Passive alert; **IPS** = Active inline blocker.
- **Forward Proxy** hides/controls **Clients**; **Reverse Proxy** protects/scales **Servers** (`Nginx`).
- **L4 LB** = Routes by IP + Port (fastest); **L7 LB** = Routes by URL/Cookie/HTTP header (smartest).

**Q1. What is the difference between a Reverse Proxy and a Load Balancer?**  
> **Answer:** A **Load Balancer**'s primary job is distributing traffic across **multiple backend servers** with health checks. A **Reverse Proxy** can sit in front of **even a single server** to provide SSL termination, caching, security hiding, and URL routing. In practice, modern tools like **Nginx, HAProxy, and AWS ALB** act as *both* a Reverse Proxy and an L7 Load Balancer!

**Q2. When would you choose a Layer 4 Load Balancer over a Layer 7 Load Balancer?**  
> **Answer:** Choose **Layer 4** for ultra-high throughput, ultra-low latency, or **non-HTTP protocols** (like raw TCP gaming servers, MQTT IoT streams, or SQL connections) where you don't need URL/cookie inspection. Choose **Layer 7** for web microservices needing `/api` path routing, SSL termination, or header inspection.

---

[← Previous: 02 — L3 Devices & Gateways](./02-L3-Gateways.md) | [Next: Chapter 08.1 — VLAN, STP & LACP →](../08-Routing-Switching/01-VLAN-STP-LACP.md)
