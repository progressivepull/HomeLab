# $3,000 Homelab Design (Ubuntu + Proxmox)

This document outlines a complete homelab build centered on:

- Ubuntu Server
- Proxmox virtualization
- Multiple test computers/VMs
- Rack‑mountable, expandable hardware
- A clean, enterprise‑style layout

---

# 1. High‑Level Architecture

Your homelab will include:

- **1× Main Proxmox Server** (primary virtualization host)
- **1× Ubuntu Server** (storage, containers, apps)
- **Managed network switch** (VLANs, trunking)
- **Multiple test clients** (VMs or small physical machines)
- **Rack + UPS** (organization and power protection)

---

# 2. Budget Overview

| Component Category | Estimated Cost |
|-------------------|----------------|
| Proxmox Server    | $2,000         |
| Ubuntu Server     | $300           |
| Networking        | $250           |
| UPS               | $200           |
| Rack + Accessories| $250           |
| **Total**         | **$3,000**     |

---

# 3. Main Proxmox Virtualization Server — ~$2,000

### Hardware

- **CPU:** AMD Ryzen 9 5900X (12c/24t) — ~$320  
- **Motherboard:** ASRock Rack X570D4U‑2L2T (dual 10GbE) — ~$450  
- **RAM:** 64GB ECC DDR4 (2×32GB) — ~$220  
- **Boot Drive:** 1TB NVMe SSD (Samsung 980 Pro) — ~$100  
- **VM Storage:** 4× 6TB Seagate IronWolf NAS HDD — ~$480  
- **Case:** Rosewill RSV‑L4500 4U rackmount — ~$150  
- **PSU:** 750W Gold — ~$110  
- **Cooling:** Noctua NH‑U12S — ~$70  

### Capabilities

- Runs **20+ VMs** comfortably  
- ECC memory for stability  
- 10GbE networking built‑in  
- ZFS‑friendly storage layout  
- Rack‑mountable and quiet  

---

# 4. Ubuntu Server (Dedicated) — ~$300

A separate physical machine for:

- File sharing  
- Docker containers  
- Backups  
- Media server  
- Monitoring stack  

### Recommended Hardware

- **Dell OptiPlex Micro (i5‑8500T, 16GB RAM, 512GB SSD)**  
  - Cost: ~$250–300 (used)

---

# 5. Networking — ~$250

### Switch

- **TP‑Link TL‑SG2210MP** (Managed, VLANs, PoE) — ~$150

### Cabling

- Cat6A 10GbE cables (5‑pack) — ~$25

### Optional

- 10GbE SFP+ NIC for Ubuntu server — ~$75

---

# 6. Power Protection — ~$200

- **APC Back‑UPS Pro 1000VA** — ~$200  
  - Provides safe shutdown and protects your Proxmox host.

---

# 7. Rack + Accessories — ~$250

- **StarTech 12U Open Frame Rack** — ~$200  
- **Rack shelf** — ~$40  
- **Extra fans** — ~$10  

---

# 8. What You Can Run

### Infrastructure Services

- Proxmox VE  
- Ubuntu Server  
- pfSense or OPNsense  
- Active Directory (Samba AD or Windows Server eval)  
- DNS, DHCP, NTP  
- Reverse proxy (Traefik, Nginx)

### Applications

- Docker / LXC containers  
- Nextcloud  
- Jellyfin / Plex  
- GitLab  
- Home Assistant  
- Grafana + Prometheus

### Test Clients

- Ubuntu Desktop  
- Windows 10/11  
- Kali Linux  
- macOS (experimental)

### Networking Features

- VLAN segmentation  
- Trunk ports  
- Firewall rules  
- VPN tunnels  

---

# 9. Summary

This $3,000 homelab gives you:

- A powerful Proxmox virtualization host  
- A dedicated Ubuntu server  
- Enterprise‑style networking  
- Clean rack organization  
- Enough compute to run dozens of VMs  
- A flexible environment for learning, testing, and development  

---

# Next Steps

If you want, I can generate:

- A **network diagram**  
- A **Proxmox VM layout**  
- A **ZFS storage plan**  
- A **shopping list**  
- A **step‑by‑step build guide**  

Just tell me what you'd like to add.
