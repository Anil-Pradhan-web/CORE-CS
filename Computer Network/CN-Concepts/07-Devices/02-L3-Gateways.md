[← Previous: 01 — L1 & L2 Devices](./01-L1-L2-Devices.md) | [Next: 03 — Firewalls, Proxies & Load Balancers →](./03-Firewall-LB.md)

# Chapter 07.2 — Layer 3 Devices (Router, Layer 3 Switch & Gateway)

## 1. Router (The Traffic Director Between Different Networks)

While a **Switch** connects devices *inside the same network (LAN)* using MAC addresses, a **Router** connects **two or more DIFFERENT IP networks** together using **Layer 3 IP addresses**!

```
  [ LAN A: 192.168.1.0/24 ] <---> [ ROUTER ] <---> [ LAN B: 10.0.0.0/24 ]
        Broadcast Domain 1        (Stops L2        Broadcast Domain 2
                                  Broadcasts!)
```

### Key Responsibilities of a Router
1. **Path Selection & Packet Forwarding:** Reads Destination IP, checks its **Routing Table** (Longest Prefix Match), decrements **TTL**, swaps Layer 2 MAC headers, and sends the packet out the best interface.
2. **Breaks Broadcast Domains:** Routers **NEVER forward Layer 2 broadcasts** (`FF:FF:FF:FF:FF:FF`, ARP, DHCP Discover) from one network to another!
3. **Interconnecting Different Media:** Can bridge Ethernet LANs to Fiber WANs, MPLS, or 5G.
4. **Network Services:** Often runs **NAT/PAT**, **DHCP Server/Relay**, **ACLs**, and **Dynamic Routing Protocols (OSPF, BGP, EIGRP)**.

### Inside a Router (Quick Architecture View)
- **Input Ports:** Receive bits, check L2 frame, look up Forwarding Table.
- **Switching Fabric:** Internal high-speed backplane (Memory, Bus, or Crossbar) moving packet from Input Port → Output Port.
- **Output Ports:** Queue packets (FIFO / Priority QoS) and transmit onto outgoing wire.
- **Routing Processor (Control Plane):** Runs OSPF/BGP and builds the routing table.

---

## 2. Layer 2 Switch vs Router vs Layer 3 (Multilayer) Switch

In large corporate buildings with 20 VLANs, sending all inter-VLAN traffic up a single 1G cable to an external Router becomes slow. Enter the **Layer 3 Switch**!

### What is a Layer 3 Switch (Multilayer Switch)?
A **Layer 3 Switch** looks like a normal 24/48-port switch, **PLUS it has Routing capability built directly into hardware ASIC chips**!
- It uses **SVIs (Switch Virtual Interfaces)**—virtual router interfaces assigned to each VLAN (`interface vlan 10` = `10.0.10.1`)—to route between VLANs at **ultra-fast hardware wire speed**!

### Comparison Table: L2 Switch vs L3 Switch vs Router

| Feature | Layer 2 Switch | Layer 3 (Multilayer) Switch | Router |
| :--- | :--- | :--- | :--- |
| **OSI Layer** | Layer 2 | **Layer 2 + Layer 3** | **Layer 3** |
| **Forwarding Engine** | MAC Address Table (ASIC) | MAC Table + IP Routing Table (**ASIC**) | IP Routing Table (CPU/NPU) |
| **Inter-VLAN Routing?** | **No** (needs external router) | **Yes** (ultra-fast via SVI!) | Yes |
| **WAN Interfaces & NAT?** | No | Rarely (mainly Ethernet LAN/DC) | **Yes** (NAT, VPNs, BGP, MPLS, Serial/WAN) |
| **Where Used** | Floor access layer | **Campus Core / Spine-Leaf DC** | **Internet / WAN Edge** |

---

## 3. Gateway (Default Gateway vs Protocol Gateway)

The word **"Gateway"** is used in two slightly different ways—know both!

1. **Default Gateway (95% of daily usage):**
   - Simply the **Router IP address** your PC uses whenever you send traffic *outside* your local subnet!
   - *Example:* Your PC is `192.168.1.25/24`. Your Default Gateway is `192.168.1.1`. When you browse `youtube.com`, your PC hands the packet to `192.168.1.1`.
2. **Protocol / Application Gateway (Layer 7):**
   - A device/software that translates between **two completely different protocols or network architectures** (e.g., Voice/VoIP Gateway translating office SIP calls to old landline PSTN, or an **API Gateway** in microservices!).

---

## 4. What to Remember & Corporate Interview Q&A

- **Router = L3**, connects **different IP subnets**, breaks **BOTH Collision and Broadcast Domains**.
- **Layer 3 Switch** = Switch + Router inside **ASIC hardware**, used for ultra-fast Inter-VLAN routing (**SVI**) and Spine-Leaf data centers.
- **Default Gateway** = The local exit door (router IP) to reach outside subnets / the Internet.

**Q1. If a Layer 3 Switch can route packets at hardware speed, why do companies still buy Routers?**  
> **Answer:** A Layer 3 Switch is optimized for high-density **Ethernet/Fiber LAN routing** (Inter-VLAN, OSPF inside a campus/DC), whereas a dedicated **Router** has huge BGP table memory (millions of Internet routes), specialized WAN interfaces, deep QoS buffers, and heavy **NAT / IPsec VPN** capabilities needed at the WAN/Internet edge.

**Q2. What happens if you configure a valid IP and Subnet Mask on a laptop, but leave the Default Gateway blank?**  
> **Answer:** The laptop can talk normally to **devices inside its own local subnet** (like local printers or same-LAN PCs), **but it cannot reach the Internet or any other subnet** because it has no exit router!

---

[← Previous: 01 — L1 & L2 Devices](./01-L1-L2-Devices.md) | [Next: 03 — Firewalls, Proxies & Load Balancers →](./03-Firewall-LB.md)
