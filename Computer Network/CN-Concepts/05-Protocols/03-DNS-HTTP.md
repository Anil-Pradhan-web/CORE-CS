[← Previous: 02 — DHCP, ARP & ICMP](./02-DHCP-ARP-ICMP.md) | [Next: 04 — Email, File & NTP →](./04-Mail-File-NTP.md)

# Chapter 05.3 — DNS & HTTP/HTTPS (The Web Backbone)

## 1. DNS (Domain Name System) — *"The Phonebook of the Internet"*

Humans remember `google.com` easily, not `142.250.183.14`. Computers route using IP addresses, not domain names. **DNS** translates domain names into IP addresses on **Port 53** (mainly UDP; TCP for large responses / Zone Transfers).

### The DNS Hierarchy (Distributed Worldwide Database)
No single server holds every website on Earth—DNS is a distributed tree:

```
                    [ . (Root DNS Servers - 13 Logical Clusters) ]
                        /               |               \
                   [ .com ]          [ .org ]         [ .in ]     <-- TLD Servers
                    /    \                               |
           [google.com] [amazon.com]                [iitd.ac.in]  <-- Authoritative Servers
```

1. **DNS Resolver (Recursive Resolver):** Usually your ISP (`8.8.8.8` Google, `1.1.1.1` Cloudflare). Does all the legwork for your laptop!
2. **Root DNS Server:** Knows where all Top-Level Domains (`.com`, `.org`, `.in`) live.
3. **TLD (Top-Level Domain) Server:** Manages `.com`, `.net`, `.in`, etc. Points to the domain's Authoritative server.
4. **Authoritative Name Server:** Owns the actual final IP record for `example.com` (managed via Route53, Cloudflare, GoDaddy).

### Recursive vs Iterative DNS Query (Frequently Asked!)
- **Recursive Query:** Your laptop → DNS Resolver: *"Give me the final IP for `openai.com`—don't come back empty-handed!"* (The resolver does the searching).
- **Iterative Query:** DNS Resolver → Root/TLD: *"Ask me next step if I don't know; Root says 'Go ask `.com` TLD'; TLD says 'Go ask Authoritative server'."*
- **DNS Caching & TTL:** Once resolved, your browser, OS, and ISP cache `openai.com → IP` for its **TTL (Time to Live)** seconds so the next lookup takes **0–1 ms**!

### Important DNS Record Types (Memorize!)

| Record | Stands For | What It Maps | Example |
| :---: | :--- | :--- | :--- |
| **`A`** | Address (IPv4) | Domain → **IPv4 address** | `google.com → 142.250.183.14` |
| **`AAAA`** | Quad-A (IPv6) | Domain → **IPv6 address** | `google.com → 2404:6800:...` |
| **`CNAME`** | Canonical Name | Alias Domain → **Another Domain** | `www.shop.com → shop.com` |
| **`MX`** | Mail Exchange | Domain → **Email Server** | `company.com → mail.google.com` |
| **`NS`** | Name Server | Domain → **Authoritative DNS Server** | `company.com → ns1.cloudflare.com` |
| **`PTR`** | Pointer | **IP → Domain** (Reverse DNS Lookup!) | `8.8.8.8 → dns.google` |
| **`TXT`** | Text | Human/Machine text (Domain ownership, **SPF/DKIM** email security) | `"v=spf1 include:_spf.google.com ~all"` |
| **`SOA`** | Start of Authority | Admin metadata, serial number & refresh timers for a DNS zone | — |

---

## 2. HTTP & HTTPS — *"How Web Browsers & APIs Talk"*

**HTTP (Hypertext Transfer Protocol)** is a **Stateless**, Application-Layer (**Port 80**) request-response protocol.

- **Why "Stateless"?** By itself, HTTP forgets who you are after every request! To remember logins and shopping carts, websites use **Cookies, Sessions, and JWT Tokens**.

### HTTPS = HTTP + TLS/SSL (**Port 443**)
Plain HTTP sends passwords and tokens in **clear text** (anyone on public Wi-Fi can sniff it!). **HTTPS** wraps HTTP inside **TLS (Transport Layer Security)** encryption providing:
1. **Confidentiality** (Encrypted data)
2. **Integrity** (Tamper detection)
3. **Authentication** (Digital Certificates verifying it is truly your bank, not a fake site!)

### Common HTTP Methods (CRUD Operations — Must Know for Backend & Interviews!)

| Method | Action | Idempotent? | Safe? | Example |
| :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Read / Fetch data | Yes | Yes | Load webpage or `GET /users/5` |
| **`POST`** | Create new resource / Submit form | **No** | No | Create user or make payment |
| **`PUT`** | Replace entire resource | **Yes** | No | Update full user profile |
| **`PATCH`** | Partially update resource | Sometimes | No | Change only email address |
| **`DELETE`** | Remove resource | **Yes** | No | `DELETE /users/5` |
| **`HEAD`** | Same as GET, but headers only (no body) | Yes | Yes | Check file size / last modified |

*(Idempotent = calling the same request 5 times has the exact same final state as calling it once!)*

### HTTP Status Codes (Memorize the Categories!)

| Range | Category | Must-Know Codes |
| :---: | :--- | :--- |
| **1xx** | Informational | `101 Switching Protocols` (used when upgrading HTTP → **WebSocket**!) |
| **2xx** | **Success** | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | **Redirection** | `301 Moved Permanently`, `302 Found` (Temp redirect), `304 Not Modified` (Use browser cache!) |
| **4xx** | **Client Error** | `400 Bad Request`, `401 Unauthorized` (not logged in), `403 Forbidden` (no permission), `404 Not Found`, `429 Too Many Requests` |
| **5xx** | **Server Error** | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

---

## 3. Evolution: HTTP/1.1 → HTTP/2 → HTTP/3

- **HTTP/1.1 (1997):** Added **Persistent Connections (`Keep-Alive`)** so TCP didn't reopen for every single image. Still suffered from **HTTP Head-of-Line (HoL) Blocking** (one slow request stalls others on that TCP connection, so browsers opened ~6 parallel TCP connections).
- **HTTP/2 (2015):** Binary framing + **Multiplexing** (send CSS, JS, images simultaneously over **1 single TCP connection**) + **HPACK Header Compression**. *(Faster, but still suffers from **TCP-level HoL blocking** if 1 TCP packet drops!)*
- **HTTP/3 (2022):** Runs over **QUIC (UDP)** instead of TCP! Zero TCP HoL blocking, built-in TLS 1.3, faster **0-RTT/1-RTT** handshakes, and seamless Wi-Fi → 5G switching!

---

## 4. What to Remember & Corporate Interview Q&A

- **DNS:** `A` = IPv4, `AAAA` = IPv6, `CNAME` = alias, `MX` = mail, `PTR` = reverse IP→name.
- **HTTP:** Stateless; `2xx` OK, `3xx` Redirect, `4xx` Your mistake, `5xx` Server crashed.
- **`401` vs `403`:** `401` = *"Who are you? Log in first."* `403` = *"I know who you are, and you're NOT allowed!"*

**Q1. What is the difference between a Recursive and an Iterative DNS query?**  
> **Answer:** In a **recursive query**, the client asks a resolver to get the final IP and wait until it brings the complete answer. In an **iterative query**, the DNS server responds with the best referral it has (e.g., *"I don't know, ask `.com` TLD"*), and the resolver keeps asking step-by-step down the tree.

**Q2. What happens if `CNAME` points to an IP address directly?**  
> **Answer:** That is **invalid**! `CNAME` must always point to **another domain name** (e.g., `blog.site.com → site.com`), whereas `A`/`AAAA` records point to **IP addresses**. Also, a `CNAME` cannot coexist with other records on the root apex domain (`example.com`).

---

[← Previous: 02 — DHCP, ARP & ICMP](./02-DHCP-ARP-ICMP.md) | [Next: 04 — Email, File & NTP →](./04-Mail-File-NTP.md)
