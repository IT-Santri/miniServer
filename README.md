# 🖥️ Low-Power 24/7 Home Lab & Production Mini Server

![Debian](https://img.shields.io/badge/OS-Debian%20Linux-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker%20%26%20Portainer-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Network-Cloudflare%20Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![CasaOS](https://img.shields.io/badge/Dashboard-CasaOS-00A8E8?style=for-the-badge)

A cost-effective, energy-efficient, 24/7 production home-lab infrastructure designed to host educational web portals, network management tools, and self-hosted fleet GPS tracking without recurring cloud/SaaS subscription fees.

---

## 📸 Hardware & Dashboard Preview

| Physical Mini Server Hardware | Live Container & Resource Dashboard |
| :---: | :---: |
| ![Hardware Setup](images/setup-hardware.jpg) | ![Dashboard Preview](images/dashboard-preview.png) |
| *Consolidating 2x ARM STB nodes into 1x Dell Wyse 5070* | *Real-time monitoring via CasaOS & Portainer* |

🎥 <b>Video Documentation:</b> <a href="https://youtu.be/Yy9BZw6MDOo" target="_blank" rel="noopener noreferrer">Watch the Hardware &amp; Migration Log on YouTube</a> <i>(Indonesian commentary showing live hardware and system migration)</i>


---

## 🏗️ Network & Traffic Architecture

All web applications are securely exposed to the internet **without opening router firewall ports** and **without paying for a Static Public IP**, utilizing Zero-Trust Cloudflare Tunnels.

```text
[ Internet / Public Users ]
           │
           ▼ (HTTPS / SSL Encrypted)
[ Cloudflare Edge Network ]
           │
           ▼ (Outbound Encrypted Tunnel - cloudflared)
+-------------------------------------------------------------------+

|  Dell Wyse 5070 (Debian Linux + Docker Engine)                    |
|                                                                   |
|  +-- [WEB] Web Portal & Academic Info System (Nginx / PHP)        |
|  +-- [GPS] TracCar Server (Self-Hosted Real-Time Tracking)        |
|  +-- [DNS] AdGuard Home (Network-Wide DNS & Ad Blocking)          |
|  +-- [NET] Mikhmon (MikroTik Hotspot & Billing Manager)           |
|  +-- [OPS] Portainer & Watchtower (Management & Auto-Update)      |
+-------------------------------------------------------------------+
```

---

## ⚡ Infrastructure Optimization: ARM to x86_64 Migration

To improve reliability, simplify maintenance, and expand memory headroom for 24/7 operation, the infrastructure was consolidated from two resource-constrained ARM TV boxes into a single x86_64 thin client.

| Specification | Legacy Setup (2x Nodes) | Upgraded Setup (1x Consolidated Node) |
| :--- | :--- | :--- |
| **Device Model** | 2x ZTE STB HG680P | **Dell Wyse 5070 Thin Client** |
| **Architecture / CPU** | ARM Cortex-A53 (Quad-Core) | **Intel Pentium Silver J5005 (x86_64)** |
| **Memory (RAM)** | 2GB DDR3 per node (Consistently >50% load) | **8GB DDR4 RAM** |
| **Storage** | eMMC / SD Card | **128GB M.2 SATA SSD** |
| **Power Efficiency** | ~10W–12W total (2 power adapters) | **~8W–15W idle/normal (Single compact unit)** |
| **Maintenance** | Split container management across 2 IPs | **Unified Docker stack & single-node backup** |

---

## 🛠️ Hosted Services & Business Value

* **TracCar GPS Tracking Server:** Eliminates per-vehicle monthly SaaS subscription fees by hosting a private, real-time GPS tracking platform for vehicles and mobile devices.
* **Web Application Hosting:** Runs lightweight institutional portals and internal databases with automated container updates via Watchtower.
* **Network Operations:** Integrates MikroTik hotspot management (Mikhmon) and local DNS sinkholing (AdGuard Home) to optimize home/campus bandwidth.

---

## 🤝 Need Similar Cost-Effective Infrastructure?
I help small businesses, schools, and organizations build low-power 24/7 servers, deploy self-hosted TracCar GPS servers, and configure secure Cloudflare Tunnels.
* **Contact:** `kangproduksi@gmail.com`
      
