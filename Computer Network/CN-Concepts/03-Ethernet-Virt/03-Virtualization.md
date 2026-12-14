[← Previous: 02 — Cables & Media](./02-Cables-Media.md) | [Next: Chapter 04.1 — IPv4 Basics →](../04-IPv4-IPv6/01-IPv4-Basics.md)

# Chapter 03.3 — Network Virtualization (Hypervisors, vSwitch & SR-IOV)

## 1. Why Virtualization Changed Networking

In the old days, if a company needed a Web Server, a Database Server, and a Mail Server, they bought **3 separate physical machines**, each sitting 80% idle!

With **Server Virtualization**, **one powerful physical server** runs **10 or 50 Virtual Machines (VMs)** at the same time. Naturally, those 50 VMs all need IP addresses, MAC addresses, Ethernet cards, and switch ports—without plugging 50 physical cables into one server! That is **Network Virtualization**.

---

## 2. Hypervisors: Type 1 vs Type 2

A **Hypervisor** (Virtual Machine Monitor) is the software layer that slices physical CPU, RAM, disk, and NIC hardware among multiple VMs.

### Type 1 Hypervisor (Bare-Metal)
- Installed **directly onto server hardware** (no Windows/macOS underneath).
- **Examples:** **VMware ESXi**, **Linux KVM**, **Microsoft Hyper-V** (bare-metal), **Xen**.
- **Where used:** Enterprise data centers, AWS/Azure/GCP cloud servers. Fast, secure, scalable.

### Type 2 Hypervisor (Hosted)
- Runs as an **application on top of your normal OS** (Windows, macOS, Linux).
- **Examples:** **Oracle VirtualBox**, **VMware Workstation / Fusion**.
- **Where used:** Your B.Tech laptop for running Kali Linux or Ubuntu labs! Slower because every request passes through the host OS.

```
   TYPE 1 (BARE-METAL / CLOUD)             TYPE 2 (HOSTED / LAPTOP LAB)
+------+  +------+  +------+            +------+  +------+
| VM 1 |  | VM 2 |  | VM 3 |            | VM 1 |  | VM 2 |
+------+  +------+  +------+            +------+  +------+
|   Type 1 Hypervisor      |            |  Type 2 Hypervisor (VirtualBox)|
|   (ESXi / KVM / Hyper-V) |            |       Host OS (Windows/macOS)   |
+--------------------------+            +---------------------------------+
|    Physical Hardware     |            |        Physical Hardware        |
+--------------------------+            +---------------------------------+
```

### Bonus: VMs vs Containers (Docker / Kubernetes)
- **VMs** virtualize the **entire hardware + full Guest OS** (heavy, gigabytes, boots in ~30–60s).
- **Containers (Docker)** share the **host Linux kernel** and only isolate app processes using Linux namespaces and virtual network pairs (`veth` pairs, Docker `bridge0`). Lightweight, megabytes, boots in milliseconds!

---

## 3. Virtual Networking Building Blocks

Inside a physical host running a Hypervisor:

```
  +--------------+        +--------------+
  |     VM 1     |        |     VM 2     |
  | [vNIC eth0]  |        | [vNIC eth0]  |
  +------+-------+        +-------+------+
         |                        |
         v                        v
  +--------------------------------------+
  |        vSwitch (Virtual Switch)      |   <-- Software Layer 2 Switch
  |   (e.g., Open vSwitch / VMware vSwitch)     inside the Hypervisor!
  +------------------+-------------------+
                     |
                     v
            [ pNIC (Physical NIC) ]
                     |
                     v
          === Physical Ethernet Cable ===> Physical Top-of-Rack Switch
```

1. **pNIC (Physical NIC):** The real physical network card plugged into the server motherboard.
2. **vNIC (Virtual NIC):** A fake software network card inside the VM. To Ubuntu or Windows inside the VM, it looks like a real Ethernet adapter with its own **virtual MAC address** and **IP address**.
3. **vSwitch (Virtual Switch):** A **software Layer 2 switch** running inside the hypervisor.
   - Connects VMs on the same server to each other *without even leaving the server*!
   - Connects VMs out to the real physical switch via the pNIC uplink.
   - Supports MAC learning, **VLAN 802.1Q tagging**, port groups, and security policies.
   - **Popular Examples:** **Open vSwitch (OVS)**, Linux Bridge, VMware vSphere Standard/Distributed Switch.

---

## 4. VM Network Modes (VirtualBox / VMware / Cloud Labs)

When you create a VM, you see 3 classic network options—know how each behaves!

| Mode | How the VM Connects | Can Reach Internet? | Can LAN PCs Reach VM? |
| :--- | :--- | :---: | :---: |
| **Bridged** | vSwitch bridges VM directly to your physical Wi-Fi/LAN. VM gets its **own IP from your main router (DHCP)**, acting like a real separate PC on your LAN. | Yes | **Yes** |
| **NAT** | Hypervisor acts like a mini-router, translating VM's private IP behind your host laptop's IP. | Yes | **No** (unless port-forwarded) |
| **Host-Only / Internal** | Creates an isolated private mini-network **only between VMs (and/or the Host OS)**. No external access. | No | No (safe malware/lab sandbox!) |

---

## 5. VLAN Trunking Inside Virtual Environments

Just like physical switches have **Trunk ports (802.1Q)**, the cable from the server's **pNIC** to the physical switch is usually a **VLAN Trunk**.
- Suppose VM 1 belongs to `VLAN 10 (Web)` and VM 2 belongs to `VLAN 20 (Database)`.
- Both VMs live on the same physical server!
- The **vSwitch** adds the 802.1Q VLAN tag (`10` or `20`) when sending packets out of the pNIC, and keeps VM 1 and VM 2 strictly isolated at Layer 2!

---

## 6. High-Performance Virtualization: SR-IOV

While a software **vSwitch** is flexible, copying millions of packets per second in CPU software slows down ultra-heavy workloads (like 5G telco servers, high-frequency trading, or massive AI/DB clusters).

**SR-IOV (Single Root I/O Virtualization)** solves this at the hardware level:
- One physical SR-IOV NIC (**PF — Physical Function**) splits itself in hardware into dozens of independent virtual hardware slices (**VFs — Virtual Functions**).
- Each VM gets a **VF attached directly** to it, **completely bypassing the Hypervisor & vSwitch**!

| Feature | Standard vSwitch + vNIC | SR-IOV (Hardware VF) |
| :--- | :--- | :--- |
| **Data Path** | VM → vNIC → **vSwitch (CPU)** → pNIC | VM → **VF directly on pNIC hardware** |
| **Speed & Latency** | Good (slight CPU overhead) | **Near bare-metal speed, ultra-low latency** |
| **Flexibility (Live Migration, vSwitch Firewall)** | **Very Easy** | Harder / Limited |

---

## 7. Quick Intro: SDN, NFV & Overlay Networks (VXLAN)

*(Detailed deep-dive in Chapter 06 — Data Centre & Cloud)*
- **NFV (Network Functions Virtualization):** Replacing expensive physical boxes (hardware Firewall, Router, Load Balancer) with **VMs/Containers** running firewall/router software!
- **SDN (Software-Defined Networking):** Controlling hundreds of switches/vSwitches from **one central software controller** instead of configuring each switch manually.
- **VXLAN / GRE (Overlay Networks):** Wrapping Layer 2 Ethernet frames inside Layer 4 UDP packets so VMs can migrate anywhere across a huge cloud data center while keeping their original IP & MAC!

---

## 8. What to Remember & Corporate Interview Q&A

- **Type 1 Hypervisor** = Bare-metal (ESXi, KVM, Hyper-V) for **Servers/Cloud**. **Type 2** = App on OS (VirtualBox) for **Laptops**.
- **vSwitch** connects VMs inside a host; **Bridged** puts VM on the real LAN; **NAT** hides VM behind host IP; **Host-Only** isolates it completely.
- **SR-IOV** bypasses the hypervisor/vSwitch for bare-metal performance.

**Q1. Two VMs are on the same physical server and talk to each other. Does their traffic hit the physical switch outside the server?**  
> **Answer:** **No**, if they are in the same subnet/VLAN on the same **vSwitch**, the vSwitch forwards frames directly in memory inside the host—super fast! *(Only if they are in different VLANs needing external Layer 3 routing, traffic goes up to a router/L3 switch and back—unless distributed L3 routing inside SDN handles it locally).*

**Q2. When would you choose Bridged vs NAT mode for a VM?**  
> **Answer:** Use **Bridged** when you want the VM to act like an independent server accessible by other devices on your LAN (e.g., hosting a web app or SSH server on your local network). Use **NAT** when the VM just needs outgoing Internet access safely behind your laptop's IP.

---

[← Previous: 02 — Cables & Media](./02-Cables-Media.md) | [Next: Chapter 04.1 — IPv4 Basics →](../04-IPv4-IPv6/01-IPv4-Basics.md)
