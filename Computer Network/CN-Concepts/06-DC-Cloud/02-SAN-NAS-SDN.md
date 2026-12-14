[← Previous: 01 — DC Architecture](./01-DC-Architecture.md) | [Next: 03 — Cloud & VPC →](./03-Cloud-VPC.md)

# Chapter 06.2 — Storage Networking (SAN/NAS) & SDN, NFV, VXLAN

## 1. Storage Networking: DAS vs NAS vs SAN

In corporate data centers, applications don't store critical databases on a single server's internal hard disk—if that server's motherboard burns, data is lost! Instead, servers connect over the network to **central enterprise storage arrays**.

### 1. DAS (Direct-Attached Storage)
- Storage plugged **directly** into one server (internal NVMe/SATA drives or external USB/SAS cable).
- Fast and simple, **cannot be easily shared** across multiple servers.

### 2. NAS (Network-Attached Storage) — *"Shared Network Folder"*
- A dedicated file server plugged into your regular **Ethernet LAN**.
- Provides **File-level storage** (you see folders and files over the network!).
- **Protocols used:** **SMB / CIFS** (Windows) and **NFS** (Linux/Unix).
- **Analogy:** Like Google Drive inside your office LAN—multiple PCs and servers mount the same shared folder simultaneously.
- **Best for:** Backups, shared office documents, media files, home/SMB storage.

### 3. SAN (Storage Area Network) — *"Ultra-Fast Raw Hard Drive Over Network"*
- A separate, dedicated, ultra-fast, redundant network connecting servers to **high-speed enterprise disk arrays**.
- Provides **Block-level storage** (raw disk blocks—to Linux/Windows, a SAN drive looks like a local `C:\` or `/dev/sdb` hard disk!).
- **Protocols used:**
  - **Fibre Channel (FC):** Specialized non-Ethernet storage switches & fiber HBAs (8/16/32/64 Gbps). Ultra-low latency, expensive.
  - **iSCSI:** Sends raw SCSI disk blocks inside normal **IP/TCP packets** over Ethernet! Cheaper, uses standard switches.
  - **FCoE:** Fibre Channel over Ethernet.
- **Best for:** Heavy production **Databases (Oracle, PostgreSQL, SQL Server)**, **VMware VM datastores**, and high-IOPS apps.

### DAS vs NAS vs SAN Summary Table

| Feature | DAS | NAS | SAN |
| :--- | :--- | :--- | :--- |
| **Access Type** | Local Block | **File-level** | **Block-level** |
| **Network** | None (Direct cable) | Standard Ethernet TCP/IP | Dedicated high-speed storage fabric |
| **Protocols** | SATA, SAS, NVMe | **NFS, SMB/CIFS** | **Fibre Channel, iSCSI, FCoE** |
| **OS Sees It As** | Local disk | Network shared folder (`\\nas\files`) | **Raw local hard disk** (`/dev/sdb`) |
| **Cost & Performance** | Low cost, single server | Medium cost, easy sharing | High cost, **highest IOPS & lowest latency** |

---

## 2. SDN (Software-Defined Networking)

### The Problem With Traditional Switches/Routers
Every router and switch traditionally had **two brains glued inside the same box**:
1. **Control Plane (The Brain):** Decides *where* packets should go (builds routing tables, runs OSPF/STP).
2. **Data Plane (The Muscle):** Actually moves/forwards incoming packets out of ports at hardware speed.

If a company had **500 switches**, engineers had to SSH into 500 switches manually to update rules—slow and error-prone!

### How SDN Fixes It
**SDN decouples (separates) the Control Plane from the Data Plane!**

```
+-------------------------------------------------------+
|              SDN APPLICATIONS (UI / Automation)       |
+-------------------------------------------------------+
                         ^  Northbound API (REST/Python)
                         v
+-------------------------------------------------------+
|           CENTRALIZED SDN CONTROLLER (The Brain)      |
+-------------------------------------------------------+
     |                    |                    |   Southbound API (e.g., OpenFlow)
     v                    v                    v
 [Switch 1]          [Switch 2]           [Switch 3]   <-- Dumb fast Data Plane!
```

- **Control Plane** moves to a **central software SDN Controller** (like Cisco ACI, VMware NSX, ONOS).
- **Data Plane** stays in fast physical/virtual switches—they just obey forwarding tables pushed by the Controller!
- **Northbound API:** REST APIs allowing Python scripts / cloud portals to program the network automatically.
- **Southbound API:** Protocols like **OpenFlow** or NETCONF that talk from Controller down to switches.

---

## 3. NFV (Network Functions Virtualization)

- **Traditional way:** Buy a ₹20 lakh hardware Cisco Firewall box + a hardware F5 Load Balancer box + a hardware Router box.
- **NFV way:** Run **software firewalls, virtual routers, and load balancers as VMs or Containers** (called **VNFs — Virtual Network Functions**) on normal standard x86 servers!
- **Benefit:** Spin up a new firewall or load balancer in **10 seconds via code**, scale up/down automatically, and slash hardware costs!

> **SDN vs NFV in One Line:**  
> - **SDN** = Separates Control Plane from Data Plane to automate network paths centrally.  
> - **NFV** = Turns physical network hardware appliances (firewalls, LBs, routers) into software VMs/containers!  
> *(They work best together, just like peanut butter and jelly!)*

---

## 4. VXLAN (Solving the Cloud VLAN Limit!)

- Traditional **VLANs (802.1Q)** use a **12-bit ID** → max **4,094 isolated networks**.
- **Problem:** AWS or Azure has **millions** of customers, and every customer needs multiple private virtual networks! 4,094 is way too tiny! And VLANs don't easily stretch across Layer 3 Spine-Leaf routers.
- **Solution — VXLAN (Virtual Extensible LAN):**
  - An **Overlay Network** protocol that wraps a full Layer 2 Ethernet frame **inside a Layer 4 UDP packet** (Port **4789**)!
  - Uses a **24-bit VNI (VXLAN Network Identifier)** → supports up to **16.7 Million ($2^{24}$)** isolated virtual networks!
  - Lets a VM keep its same IP and Layer 2 network even when migrating across different racks across a Layer 3 Spine-Leaf fabric (often paired with **BGP EVPN**).

---

## 5. What to Remember & Corporate Interview Q&A

- **NAS = File-level** (`SMB/NFS`, over Ethernet); **SAN = Block-level** (`Fibre Channel/iSCSI`, high-speed DBs/VMs).
- **SDN** = Decouples **Control Plane** from **Data Plane** using a central controller + OpenFlow.
- **NFV** = Replaces proprietary hardware boxes (firewall/LB) with software VNFs.
- **VXLAN** = 24-bit VNI (**16M networks** vs 4,094 VLANs), encapsulates L2 frames inside **UDP port 4789**.

**Q1. What is the difference between SAN and NAS? If a company wants a shared folder for HR PDFs vs storage for a high-traffic SQL database, which goes where?**  
> **Answer:** **NAS** gives **file-level** access over standard Ethernet (`SMB`/`NFS`)—ideal for HR PDFs and shared folders. **SAN** gives ultra-fast **block-level** storage (`Fibre Channel`/`iSCSI`) that appears like a raw local disk—ideal for high-performance SQL databases and VM datastores.

**Q2. How does VXLAN solve the limitations of traditional VLANs in cloud data centers?**  
> **Answer:** First, 802.1Q VLANs cap at **4,094 IDs**, while VXLAN's 24-bit VNI scales to **16.7 million** multi-tenant networks. Second, VXLAN tunnels Layer 2 frames inside **UDP/IP packets**, allowing Layer 2 networks to span seamlessly across Layer 3 Spine-Leaf fabrics.

---

[← Previous: 01 — DC Architecture](./01-DC-Architecture.md) | [Next: 03 — Cloud & VPC →](./03-Cloud-VPC.md)
