# 🛡️ Zero-Trust Multi-Branch Enterprise Network (Cisco Packet Tracer)

A production-style **HQ + Branch Enterprise Network** designed and hardened in **Cisco Packet Tracer** following **Zero-Trust & Least-Privilege** security principles. Every router configuration was independently verified using my [AI-Powered Cisco Config Security Auditor v2](https://kirujith-cisco-auditor.streamlit.app), achieving a **100/100 SECURE (0 Issues)** compliance score.

---

## 🏗️ Network Architecture & IP Plan

| Site | VLAN | Network Name | Subnet | Default Gateway | Devices / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HQ** | VLAN 10 | `IT_ADMIN` | `192.168.10.0/24` | `192.168.10.1` | `HQ-Admin-PC` (DHCP) — Full Management Access |
| **HQ** | VLAN 20 | `SALES` | `192.168.20.0/24` | `192.168.20.1` | `HQ-Sales-PC` (DHCP) — HTTP-Only to Server |
| **HQ** | VLAN 30 | `SERVERS` | `192.168.30.0/24` | `192.168.30.1` | `HQ-Server` (`192.168.30.10` Static) — Internal Web/DNS |
| **Branch** | VLAN 40 | `BRANCH_STAFF` | `192.168.40.0/24` | `192.168.40.1` | `Branch-Staff-PC` (DHCP) — HTTP-Only to HQ Server |
| **Branch** | VLAN 50 | `GUEST_NETWORK` | `192.168.50.0/24` | `192.168.50.1` | `Branch-Guest-PC` (DHCP) — 100% Isolated from Corp LAN |
| **WAN** | — | `HQ ↔ Branch` | `10.0.0.0/30` | `10.0.0.1` / `10.0.0.2` | Point-to-Point OSPF Area 0 Backbone |

---

## 🔐 7 Enterprise & Zero-Trust Controls Implemented

1. **VLAN Segmentation & Router-on-a-Stick (802.1Q):** Isolated Admin, Sales, Server, Branch Staff, and Guest traffic across 5 dedicated VLANs with restricted trunk allowed lists.
2. **Automated Router DHCP Pools:** Excluded static/gateway ranges (`.1–.10`) and automated host IP assignment across all client VLANs.
3. **OSPF Area 0 Dynamic Routing with Passive Interfaces:** Seamless HQ ↔ Branch routing with `passive-interface` enabled on all LAN subinterfaces to prevent rogue OSPF neighbor injection.
4. **Zero-Trust Server Firewall (`ZERO_TRUST_SERVERS` Extended ACL):**
   - `IT_ADMIN` (`VLAN 10`): Full access to `HQ-Server`.
   - `SALES` (`VLAN 20`) & `BRANCH_STAFF` (`VLAN 40`): Strictly **TCP Port 80 (HTTP)** only to `192.168.30.10` (ICMP/Ping and all other ports blocked).
   - `GUEST_NETWORK` (`VLAN 50`): Completely denied with logging.
5. **Branch Guest Isolation (`GUEST_ISOLATION` Extended ACL):** Blocks `VLAN 50` from reaching any corporate subnet (`VLAN 10, 20, 30, 40`) at the branch edge.
6. **Layer 2 Switch Hardening & Port Security:** Enabled `switchport port-security` (`maximum 1`, `mac-address sticky`, `violation shutdown`), `spanning-tree portfast`, and administratively shut down all unused switch ports (`Fa0/4–24`, `Gig0/2`).
7. **Full Cisco IOS Hardening (100/100 Audited):** Configured `enable secret`, `service password-encryption`, RSA 2048-bit keys with **SSH v2 only** (Telnet disabled), `banner motd`, `no ip http server`, and `no ip domain-lookup`.

---

## ✅ Live Zero-Trust Verification Results

| Source Device | Target (`HQ-Server` `192.168.30.10`) | Test Type | Expected & Verified Result |
| :--- | :--- | :--- | :--- |
| `HQ-Admin-PC` (VLAN 10) | `192.168.30.10` | ICMP Ping & Web | **ALLOWED ✅** (Full Admin Access) |
| `Branch-Staff-PC` (VLAN 40) | `192.168.30.10` | ICMP Ping | **BLOCKED 🔒** (`Destination host unreachable`) |
| `Branch-Staff-PC` (VLAN 40) | `http://192.168.30.10` | Web Browser (Port 80) | **ALLOWED ✅** (Least-Privilege App Access) |
| `Branch-Guest-PC` (VLAN 50) | `192.168.30.10` | ICMP Ping & Web | **BLOCKED 🛡️** (Zero-Trust Guest Isolation) |

---

## 🤖 Automated Security Audit Proof (100/100 SECURE)

Exported `HQ-Router`'s running configuration (`report of hq router .txt`) and audited it against 9 CCNA security rules using my live **AI-Powered Cisco Config Security Auditor v2**:
- **Security Score:** `100/100 (SECURE)`
- **High-Risk Issues Found:** `0`
- **Live Auditor Tool:** https://kirujith-cisco-auditor.streamlit.app

---

## 📂 Repository Contents
- `No trust ent.pkt` — Full Cisco Packet Tracer lab topology (open in Cisco Packet Tracer 8.x+)
- `report of hq router .txt` — Hardened `HQ-Router` running configuration verified at 100/100

---

## 👤 Author
**K.Kirujith** — Computing & Network Engineering Student, Sri Lanka  
GitHub: https://github.com/kirujith2004-tech
