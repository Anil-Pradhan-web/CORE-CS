[← Previous: 02 — SAN, NAS, SDN & VXLAN](./02-SAN-NAS-SDN.md) | [Next: Chapter 07.1 — L1 & L2 Devices →](../07-Devices/01-L1-L2-Devices.md)

# Chapter 06.3 — Cloud Computing Models & VPC Networking

## 1. What is Cloud Computing?

**Cloud Computing** means renting computing power, storage, databases, and networking **over the Internet on-demand** (pay-as-you-go), instead of buying and maintaining physical servers in your own office basement.

### 5 Key Cloud Characteristics (NIST Standard)
1. **On-Demand Self-Service:** Spin up a Linux server in 30 seconds with one click/API call.
2. **Broad Network Access:** Access from anywhere via standard Internet protocols.
3. **Resource Pooling (Multi-Tenancy):** Many companies share physical hardware safely separated via virtualization & VXLAN/VPCs.
4. **Rapid Elasticity:** Automatically scale from 2 servers to 200 servers during Flipkart Big Billion Days, then shrink back!
5. **Measured Service:** Pay per hour/second/GB actually used.

---

## 2. Cloud Service Models: IaaS vs PaaS vs SaaS *(Pizza Analogy!)*

Imagine wanting pizza—how much work do YOU manage vs the vendor?

| Model | Full Form | What You Manage | What Cloud Provider Manages | Real Examples |
| :--- | :--- | :--- | :--- | :--- |
| **On-Premises** | Your Own Data Center | **Everything** (hardware, cooling, OS, app) | Nothing | College server room |
| **IaaS** | **Infrastructure as a Service** | OS, Patches, Runtime, App, Data | Physical servers, Storage, Virtualization, Networking | **AWS EC2**, Azure VMs, GCP Compute Engine |
| **PaaS** | **Platform as a Service** | **Your App Code & Data only!** | Hardware + OS + Scaling + Runtime | **Heroku, Vercel, AWS Elastic Beanstalk, Google App Engine** |
| **SaaS** | **Software as a Service** | Just use the app & enter your data | **Everything!** | **Gmail, Slack, Zoom, Google Docs, Salesforce** |

*(Modern bonus: **FaaS / Serverless** like **AWS Lambda** — you don't even manage an app server; just upload 1 function and pay per execution millisecond!)*

---

## 3. Cloud Deployment Models

1. **Public Cloud:** Hardware owned by a provider (AWS, Azure, GCP) shared across public customers via isolated virtual accounts.
2. **Private Cloud:** Dedicated cloud infrastructure used by **only one organization** (on-prem OpenStack/VMware or single-tenant hosted)—for strict banks/government rules.
3. **Hybrid Cloud:** Mix of **On-Prem Private + Public Cloud** linked via VPN or leased fiber (e.g., sensitive customer DB stays on-prem, web front-end bursts to AWS!).
4. **Multi-Cloud:** Using **2+ public clouds** together (e.g., AWS for compute + GCP for BigQuery AI) to avoid vendor lock-in and survive single-cloud outages.

---

## 4. Cloud Networking: VPC (Virtual Private Cloud)

When you join a corporate tech team, **you won't plug cables into Cisco routers—you will configure a VPC** in AWS/Azure/GCP!

A **VPC (Virtual Private Cloud)** is your **own logically isolated private network inside a public cloud** (built under the hood using SDN + overlay encapsulation!).

### Anatomy of a Classic Production VPC

```
+--------------------------- AWS / CLOUD VPC (10.0.0.0/16) ---------------------------+
|                                                                                     |
|   [ PUBLIC SUBNET (10.0.1.0/24) ]             [ PRIVATE SUBNET (10.0.2.0/24) ]      |
|   +----------------------------+              +-------------------------------+     |
|   |  Load Balancer / Bastion   |              | App Servers & Database (RDS)  |     |
|   |  (Has Public IP)           | -----------> | (Private IP ONLY - No direct  |     |
|   +-------------+--------------+              |  incoming access from Internet)|     |
|                 |                             +---------------+---------------+     |
|                 v                                             |                     |
|      [ Internet Gateway (IGW) ] <------ [ NAT Gateway ] <-----+ (Outbound updates)  |
+-----------------|-------------------------------------------------------------------+
                  v
            THE INTERNET
```

### Key VPC Components You Must Know for Interviews!
1. **CIDR Block:** Private IP range assigned to your VPC (e.g., `10.0.0.0/16` = 65,536 IPs).
2. **Subnets (Public vs Private):**
   - **Public Subnet:** Has a route to an **Internet Gateway (IGW)** so Load Balancers/Web servers are reachable from the Internet.
   - **Private Subnet:** **No direct IGW route!** Backend microservices & Databases sit here safely hidden from hackers.
3. **Internet Gateway (IGW):** Virtual router enabling 2-way traffic between Public Subnets and the Internet.
4. **NAT Gateway:** Sits in a Public Subnet so servers inside a **Private Subnet** can go *outbound* to download OS security patches (`apt update`), while blocking strangers from initiating inbound connections to them!
5. **Route Tables:** Rules telling subnets where traffic goes (`10.0.0.0/16 → Local`, `0.0.0.0/0 → IGW` or `NAT Gateway`).
6. **Security Groups vs NACLs (VERY Popular Cloud Interview Question!):**

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Applies At** | **Instance / vNIC level** (each VM/EC2) | **Subnet boundary** (all VMs in subnet) |
| **Statefulness** | **Stateful** *(allow inbound `443` → outbound reply auto-allowed!)* | **Stateless** *(must explicitly allow BOTH inbound AND outbound ephemeral ports!)* |
| **Rule Types** | **Allow rules ONLY** (implicit deny everything else) | **Both Allow AND Deny** rules (evaluated in rule-number order!) |

7. **Hybrid & Cross-VPC Connectivity:**
   - **VPC Peering / Transit Gateway:** Privately connects two VPCs without touching the public Internet.
   - **Site-to-Site VPN:** Encrypted IPsec tunnel over the Internet from office → cloud.
   - **AWS Direct Connect / Azure ExpressRoute:** Dedicated **private physical fiber link** from your office/DC straight to AWS/Azure (consistent speed, doesn't traverse the messy public Internet!).

---

## 5. Edge Computing & CDN (Bonus Cloud Topic)

- **CDN (Content Delivery Network — Cloudflare, CloudFront, Akamai):** Stores copies of static images, videos, and JS files in **hundreds of Edge PoPs (Points of Presence)** near users worldwide (using **Anycast DNS**). Result: Bengaluru user gets files from Bengaluru PoP in **5 ms** instead of fetching from a US server in **220 ms**!
- **Edge Computing:** Running small compute logic directly at those edge nodes (or IoT factories) instead of sending everything back to a distant cloud region.

---

## 6. What to Remember & Corporate Interview Q&A

- **IaaS** = Rent VM/Network (`EC2`); **PaaS** = Deploy code only (`Vercel/Heroku`); **SaaS** = Ready app (`Gmail`).
- **Private Subnet** uses **NAT Gateway** for outbound Internet updates; **Public Subnet** uses **IGW**.
- **Security Group = Stateful, Allow-only, Instance-level.** **NACL = Stateless, Allow+Deny, Subnet-level.**

**Q1. Why do production databases sit in a Private Subnet instead of a Public Subnet?**  
> **Answer:** Even with strong passwords, exposing a database to the public Internet attracts constant brute-force and vulnerability scans. Placing it in a **Private Subnet** guarantees no public IP and zero direct inbound route from the Internet—only your backend servers inside the VPC can talk to it!

**Q2. What is the difference between a Stateful Security Group and a Stateless NACL?**  
> **Answer:** Because a **Security Group is stateful**, if you allow inbound traffic on port `443`, return traffic back to the user is **automatically permitted**. A **NACL is stateless**, meaning it forgets incoming connections—so you must create rules for *both* inbound port `443` and outbound ephemeral ports (`1024–65535`).

---

[← Previous: 02 — SAN, NAS, SDN & VXLAN](./02-SAN-NAS-SDN.md) | [Next: Chapter 07.1 — L1 & L2 Devices →](../07-Devices/01-L1-L2-Devices.md)
