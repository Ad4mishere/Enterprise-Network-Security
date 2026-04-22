# 07 - DMZ (Demilitarized Zone)

---

## Purpose

The purpose of the DMZ is to securely expose services to untrusted networks while protecting internal infrastructure.

The DMZ acts as a controlled boundary between the internet and internal networks, ensuring that public-facing services do not introduce risk to critical systems.

---

## Design Overview

A dedicated DMZ network was implemented to host externally accessible services.

Network configuration:

- Subnet: 192.168.20.0/24  
- Gateway: 192.168.20.1 (OPNsense)

A Linux-based server was deployed within the DMZ to simulate a public-facing service.

---

## Design Principles

The DMZ is built on the following principles:

- **Isolation** - No direct access to internal networks  
- **Controlled exposure** - Only required services are exposed externally  
- **Least privilege** - Only necessary communication is allowed  
- **Defense in depth** - Multiple layers of control are enforced  

---

## Service Deployment

A Linux VPS was deployed in the DMZ to simulate a public-facing service.

The system is used for:

- Web services (HTTP/HTTPS)  
- Administrative access (SSH)  
- Security testing and validation  

---

## Firewall Architecture

Firewall rules were implemented on the DMZ interface using a top-down evaluation model.

---

### 1. Internal Network Isolation

All access from the DMZ to internal networks is explicitly blocked:

- Destination: 192.168.1.0/24 (Servers)  
- Destination: 192.168.10.0/24 (Clients)  

This prevents lateral movement in case of compromise.

---

### 2. DNS Enforcement

DNS traffic is strictly controlled:

- Allowed: DMZ → Firewall (192.168.20.1) on port 53  
- Blocked: DMZ → any on port 53  

This ensures all DNS queries are handled by the firewall and prevents bypassing security controls.

---

### 3. DHCP Support

DHCP traffic is allowed:

- UDP 68 → 67  

This enables the DMZ host to receive network configuration automatically.

---

### 4. Firewall Self-Protection

Access to the firewall is explicitly blocked:

- Destination: This Firewall  

This prevents unauthorized access to management services such as GUI, SSH, or API.

---

### 5. Controlled Outbound Access

Outbound traffic from the DMZ is allowed:

- DMZ → any  

This ensures system functionality, including:

- package updates  
- external API communication  
- service dependencies  

In production environments, this would typically be further restricted based on observed traffic patterns.

---

## Administrative Access

Administrative access to the DMZ server is restricted and controlled.

Instead of allowing inbound access from all internal systems, access is limited to trusted sources.

Firewall rule:

- Source: Client network (or specific admin host)  
- Destination: DMZ server  
- Port: 22 (SSH)  

This ensures that management access is only possible from authorized systems.

---

## Traffic Flow

### Allowed Traffic

- Internet → DMZ (via port forwarding)  
- DMZ → Internet  
- Internal (authorized) → DMZ (SSH only)  

---

### Blocked Traffic

- DMZ → Internal networks  
- DMZ → Firewall management  
- DMZ → External DNS servers  

---

## Validation

The DMZ configuration was validated through multiple tests:

---

### Connectivity

- DMZ server successfully reaches the internet  
- Services such as HTTP/HTTPS function correctly  

---

### Isolation

- DMZ cannot reach internal networks  
- Internal systems remain protected  

---

### Access Control

- SSH access is only possible from authorized internal hosts  
- Unauthorized access attempts are blocked  

---

## Security Considerations

- Public-facing services are isolated from internal infrastructure  
- DNS is centrally controlled to prevent bypass  
- Outbound traffic is allowed for functionality but can be restricted further  
- Administrative access is limited to trusted systems  

---

## Key Observations

- DMZ design focuses primarily on controlling inbound risk  
- Outbound restrictions must balance security and functionality  
- Firewall rule order is critical for correct behavior  
- Administrative access should always be restricted  

---

## Summary

The DMZ implementation provides:

- Secure exposure of services  
- Strong isolation from internal networks  
- Controlled administrative access  
- A realistic representation of enterprise network design  

This phase demonstrates the ability to design and implement a secure public-facing network segment.