[← Previous: 03 — DNS & HTTP](./03-DNS-HTTP.md) | [Next: Chapter 06.1 — Data Centre Architecture →](../06-DC-Cloud/01-DC-Architecture.md)

# Chapter 05.4 — Email, File Transfer, Remote Access, Time & Monitoring Protocols

## 1. Email Protocols (SMTP, POP3, IMAP)

Sending an email works like traditional postal mail: **one protocol sends it**, and a **different protocol picks it up from your inbox**.

```
[Sender App] --(SMTP: 25/587)--> [Sender Mail Server] --(SMTP: 25)--> [Receiver Mail Server]
                                                                               |
                                                    (POP3: 110 or IMAP: 143)   v
                                                                        [Receiver App]
```

### 1. SMTP (Simple Mail Transfer Protocol) — Port `25` / `587` (Secure Submit) / `465`
- **Role:** **Push protocol** — sends mail from your client to your mail server, and between mail servers worldwide (uses **DNS `MX` records** to find the target server!).
- **Transport:** TCP.

### 2. POP3 (Post Office Protocol v3) — Port `110` / `995` (POP3S)
- **Role:** **Pull protocol** — downloads emails to **one device** and usually **deletes them from the server**.
- **Drawback:** If you read an email on your laptop via POP3, it won't appear on your phone!

### 3. IMAP (Internet Message Access Protocol) — Port `143` / `993` (IMAPS)
- **Role:** **Modern Pull & Sync protocol** — keeps emails on the server and **syncs folders, read/unread flags, and deletions across laptop, phone, and tablet**.
- **Winner:** Almost everyone today (Gmail, Outlook, corporate mail) uses **IMAP** (or web/HTTPS APIs).

---

## 2. File Transfer Protocols (FTP, TFTP, SFTP, SCP)

| Protocol | Port(s) | Transport | Encrypted? | Key Details |
| :--- | :---: | :---: | :---: | :--- |
| **FTP** | `21` (Control), `20` (Data) | TCP | **No (Plaintext!)** | Legacy file transfer. Has **Active mode** (server connects back to client) and **Passive mode** (client opens both—better for firewalls!). |
| **FTPS** | `990` / `21` | TCP | **Yes (TLS)** | FTP wrapped with SSL/TLS certificates. |
| **SFTP** | **`22`** | TCP | **Yes (SSH)** | SSH File Transfer Protocol—**completely different from FTP**, runs inside an encrypted **SSH tunnel**! Corporate standard. |
| **SCP** | **`22`** | TCP | **Yes (SSH)** | Quick one-line terminal file copy (`scp file.zip user@server:/tmp`). |
| **TFTP** | **`69`** | **UDP** | **No** | Tiny, no login/password, used inside trusted LANs for **PXE OS booting** & backing up switch/router configs. |
| **SMB / CIFS** | **`445`** | TCP | Optional (SMBv3) | Windows shared folders (`\\server\share`) & printer sharing (Samba on Linux). |

---

## 3. Remote Access Protocols (Telnet, SSH, RDP)

### Telnet (`Port 23`, TCP) vs SSH (`Port 22`, TCP)
- **Telnet:** Gives remote command-line access, **but sends every keystroke and password in plain text!** Anyone sniffing the wire sees your admin password. **Disabled in corporate networks.**
- **SSH (Secure Shell):** Encrypted replacement for Telnet! Uses public-key/symmetric cryptography to provide secure CLI login (`ssh ubuntu@10.0.0.5`), tunneling, and SFTP.

### RDP (Remote Desktop Protocol) — `Port 3389` (TCP/UDP)
- Microsoft protocol for **graphical (GUI) desktop access** to remote Windows servers/PCs.

---

## 4. Network Time, Management & Logging (Corporate Operations Essentials!)

### 1. NTP (Network Time Protocol) — `Port 123` (UDP)
- **Why do corporate networks care so much about clock synchronization?**
  1. **Security & Auth:** Kerberos (Active Directory) and TLS certificates fail if clocks drift by more than ~5 minutes!
  2. **Incident Investigation:** If a server gets hacked, security teams correlate logs across firewalls, databases, and web servers—impossible if clocks don't match!
- **Stratum Levels:** `Stratum 0` = Atomic/GPS clock → `Stratum 1` = Primary NTP servers → `Stratum 2, 3...` = Downstream corporate servers (max Stratum = `15`, `16` = unsynchronized).

### 2. SNMP (Simple Network Management Protocol) — `Ports 161 & 162` (UDP)
- **Purpose:** Lets IT teams monitor CPU, RAM, bandwidth, and port up/down status of **thousands of switches, routers, and printers** from one dashboard!
- **Components:** **SNMP Manager** (central dashboard), **SNMP Agent** (runs on each router/switch), **MIB** (Management Information Base database of metrics identified by **OIDs**).
- **Two Directions:**
  - **Port `161`:** Manager polls Agent (`GET`, `SET`).
  - **Port `162` (Traps):** Agent proactively alerts Manager immediately if a link goes down!
- **Versions:** `v1` & `v2c` use unencrypted "community strings" (passwords in plaintext). **`SNMPv3`** adds **encryption + authentication** (corporate standard!).

### 3. Syslog — `Port 514` (UDP) / `6514` (TLS)
- Sends system & security logs from routers, firewalls, and Linux servers to one central **Log Server / SIEM** (Splunk, ELK).
- **8 Severity Levels (`0` Emergency → `7` Debug):** Remember *"Every Awesome Cisco Engineer Will Need Icecream Daily"* (`0` Emergency, `1` Alert, `2` Critical, `3` Error, `4` Warning, `5` Notice, `6` Informational, `7` Debug).

### 4. AAA Services (LDAP, RADIUS, TACACS+) — Brief Intro
- **LDAP (`389` / `636` LDAPS):** Directory lookup & user login database (Microsoft Active Directory).
- **RADIUS (`1812/1813` UDP):** Authenticates Wi-Fi/VPN users (encrypts password only).
- **TACACS+ (`49` TCP):** Cisco-created admin CLI authentication (encrypts **entire payload**, separates Auth, Authorization, Accounting).

---

## 5. What to Remember & Corporate Interview Q&A

- **Email:** **SMTP (`25/587`)** sends; **IMAP (`143/993`)** syncs across devices; **POP3 (`110/995`)** downloads & deletes.
- **SFTP (`22`)** runs over **SSH** (not FTP + TLS!).
- **NTP (`123` UDP)** keeps logs & Kerberos auth working.
- **SNMPv3** = encrypted monitoring (`161` poll, `162` trap).

**Q1. What is the difference between FTPS and SFTP?**  
> **Answer:** **FTPS** is old FTP wrapped with **TLS/SSL certificates** (still uses separate control/data channels). **SFTP** is a completely different protocol running inside a single encrypted **SSH tunnel on Port 22**, making it much simpler through firewalls and the industry standard.

**Q2. Why is NTP considered critical for corporate security?**  
> **Answer:** Authentication protocols like **Kerberos** reject logins if client/server clocks differ (replay attack defense), **TLS certificate validity** depends on accurate time, and **forensic log correlation** across servers requires synchronized timestamps.

---

[← Previous: 03 — DNS & HTTP](./03-DNS-HTTP.md) | [Next: Chapter 06.1 — Data Centre Architecture →](../06-DC-Cloud/01-DC-Architecture.md)
