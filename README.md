# 🔐 Enterprise Network Security Lab

![Topology](Images/enterprise-network-lab-picture.png)

---

## 🎯 Purpose

This project demonstrates the design and implementation of a **segmented enterprise-style network** with:

- Centralized identity (Active Directory)
- Strict firewall enforcement
- Network segmentation based on trust levels
- Endpoint hardening using Group Policy
- Secure remote access via VPN
- Network-level detection using IDS (Suricata)

The goal is to simulate how real-world infrastructure is built, secured, and validated.

---

## 🧠 Architecture Overview

The environment is built around a **central firewall (OPNsense)** that enforces all communication between networks.

### Network Zones

| Zone     | Subnet              | Trust Level |
|----------|--------------------|------------|
| Servers  | 192.168.1.0/24     | High       |
| Clients  | 192.168.10.0/24    | Medium     |
| DMZ      | 192.168.20.0/24    | Low        |
| Guest    | 192.168.33.0/24    | Untrusted  |
| VPN      | 10.10.10.0/24      | Controlled |

---

## 🔐 Security Model

The environment follows a **layered security approach**:

### 1. Network Layer (Firewall)

- Default deny
- Zone-based access control
- Strict port-based rules
- DMZ isolation

👉 See: [`02-firewall-architecture.md`](docs/02-firewall-architecture.md)

---

### 2. Identity Layer (Active Directory)

- Centralized authentication
- AD-integrated DNS
- Redundant Domain Controllers

👉 See: [`03-active-directory.md`](docs/03-active-directory.md)

---

### 3. Endpoint Layer (GPO Hardening)

- Windows Firewall (host-based segmentation)
- NTLM / LDAP / LSASS hardening
- Defender (AV + ASR)
- Advanced audit logging

👉 See: [`06-gpo-hardening.md`](docs/06-gpo-hardening.md)

---

### 4. Remote Access (VPN)

- WireGuard VPN
- Controlled access to internal networks
- Firewall-restricted trust model

👉 See: [`08-vpn.md`](docs/08-vpn.md)

---

### 5. Detection Layer (IDS)

- Suricata on WAN + DMZ
- ET Open ruleset
- Alert-based monitoring

👉 See: [`09-ids-ips.md`](docs/09-ids-ips.md)

---

## 🌐 Network Design

The network is fully segmented and routed through the firewall.

👉 See: [`01-network-foundation.md`](docs/01-network-foundation.md) :contentReference[oaicite:0]{index=0}

---

## 🔀 Segmentation Strategy

- Guest → Internal ❌ Blocked  
- DMZ → Internal ❌ Blocked  
- Clients → Servers ✅ Only required ports  
- Internet → DMZ ✅ HTTP/HTTPS only  

👉 See: [`05-segmentation.md`](docs/05-segmentation.md) :contentReference[oaicite:1]{index=1}

---

## 🌍 DMZ Design

- Public-facing web server
- Strict isolation from internal networks
- Controlled outbound traffic

👉 See: [`07-dmz.md`](docs/07-dmz.md) :contentReference[oaicite:2]{index=2}

---

## 📡 DHCP & DNS

- DHCP centralized on Domain Controller
- DHCP Relay via firewall
- AD-integrated DNS for internal systems
- Unbound DNS for guest/VPN

👉 See: [`04-dhcp-dns.md`](docs/04-dhcp-dns.md) :contentReference[oaicite:3]{index=3}

---

## 🧪 Validation

All security controls were tested and verified using:

- Network scans (blocked)
- Firewall connectivity tests
- GPO verification
- Event logging
- VPN access validation
- IDS alert generation

👉 See: [`10-validation.md`](docs/10-validation.md) :contentReference[oaicite:4]{index=4}

---

## 🛡️ Key Security Features

- ✔ Network segmentation (zone-based)
- ✔ Default deny firewall model
- ✔ Least privilege communication
- ✔ Host-based firewall enforcement
- ✔ Credential protection (LSASS, NTLM restrictions)
- ✔ Centralized logging and audit visibility
- ✔ Controlled VPN access (not fully trusted)
- ✔ IDS monitoring (Suricata)

---

## 🔥 Key Insight

A critical observation from this lab:

> Most attacks are stopped **before they even reach the target**

- Firewall blocks unauthorized traffic
- GPO prevents lateral movement
- IDS monitors only allowed traffic

This reflects real-world enterprise behavior.

---

## 🧠 Design Principles

- **Segmentation** → isolate systems by trust  
- **Default Deny** → block everything by default  
- **Least Privilege** → allow only required traffic  
- **Defense in Depth** → multiple security layers  
- **Centralized Control** → firewall enforces all traffic  

👉 See: [`00-design.md`](docs/00-design.md) :contentReference[oaicite:5]{index=5}

---

## 📁 Project Structure


.
├── diagrams/
│ └── topology.png
│
├── docs/
│ ├── 00-design.md
│ ├── 01-network-foundation.md
│ ├── 02-firewall-architecture.md
│ ├── 03-active-directory.md
│ ├── 04-dhcp-dns.md
│ ├── 05-segmentation.md
│ ├── 06-gpo-hardening.md
│ ├── 07-dmz.md
│ ├── 08-vpn.md
│ ├── 09-ids-ips.md
│ └── 10-validation.md
│
└── Images/


---

## 💥 Final Result

This lab demonstrates a **realistic enterprise security architecture** where:

- Traffic is strictly controlled  
- Systems are isolated by trust level  
- Identity is centralized  
- Endpoints are hardened  
- Remote access is controlled  
- Detection is in place  

---

## 🧠 Conclusion

This is not a simple lab.

It demonstrates:

- Architectural thinking  
- Security-first design  
- Real-world network behavior  
- Verifiable enforcement (not just configuration)

👉 The result is a **complete layered security environment**.