# 08 - VPN (Remote Access with WireGuard)

---

## Purpose

The purpose of this phase is to simulate secure remote access from an untrusted network into a segmented internal environment.

A WireGuard VPN solution was implemented to allow controlled access to internal resources while maintaining strict segmentation and security boundaries.

---

## Design Overview

The VPN solution introduces a new trust layer between untrusted and internal networks.

Network structure:

- Guest Network (Untrusted): 192.168.33.0/24  
- VPN Network: 10.10.10.0/24  
- Clients Network: 192.168.10.0/24  
- DMZ Network: 192.168.20.0/24  

Traffic flow:

Untrusted Device → VPN Tunnel → Firewall → Internal Networks

---

## VPN Architecture

A WireGuard instance was configured on the firewall.

Configuration:

- Tunnel Network: 10.10.10.0/24  
- Firewall VPN IP: 10.10.10.1  
- Client IP: 10.10.10.2  
- Protocol: UDP  
- Listen Port: 55555  

The VPN client connects to the firewall and receives an IP address within the VPN subnet.

---

## DNS Design

DNS behavior differs across networks:

- Clients → Domain Controllers (AD-integrated DNS)  
- Guest → Firewall (Unbound DNS)  
- VPN → Firewall (Unbound DNS)  
- DMZ → Firewall (Unbound DNS)  

This ensures:

- Internal systems use AD DNS  
- Untrusted and remote systems are isolated from AD DNS  

---

## Connectivity Model

### Before VPN

The guest device is isolated:

- No access to internal networks  
- No access to Clients or DMZ  
- Only internet access is allowed  

---

### After VPN

Once connected via VPN:

- Device receives VPN IP (10.10.10.2)  
- Becomes part of VPN network  
- Gains controlled access to internal resources  

---

## Firewall Rule Design (VPN Interface)

Firewall rules were applied on the VPN interface (Homedevice).
Access can be further restricted to specific services if required.

---

### 1. Firewall Protection

- Source: VPN network  
- Destination: This Firewall  
- Action: BLOCK  

Prevents access to:

- GUI  
- SSH  
- API  

---

### 2. DNS Access

- Source: VPN network  
- Destination: 10.10.10.1  
- Port: 53  

Ensures all DNS queries go through the firewall.

---

### 3. Access to Clients Network

- Source: VPN network  
- Destination: 192.168.10.0/24  

Allows remote users to access internal client resources.

---

### 4. Access to DMZ

- Source: VPN network  
- Destination: 192.168.20.0/24  

Allows interaction with exposed services.

---

### 5. Internet Access

- Source: VPN network  
- Destination: any  
- Ports: 80, 443  

Allows web access through the VPN.

---

### 6. NTP

- Source: VPN network  
- Destination: any  
- Port: 123  

Ensures time synchronization.

---

### 7. Default Deny

- Source: VPN network  
- Destination: any  
- Action: BLOCK  

All non-explicit traffic is denied.

---

## Security Model

The VPN introduces a **controlled trust elevation**:

- Guest network = untrusted  
- VPN network = semi-trusted  

Access is not fully open but governed by firewall policies.

---

## Access Control Strategy

The VPN client is allowed:

- Access to internal networks (Clients + DMZ)  
- DNS resolution via firewall  
- Internet access  

The VPN client is NOT allowed:

- Direct access to firewall  
- Access to unauthorized services  

---

## Tunnel Behavior

The VPN is configured to allow routing into internal networks.

This can operate in two modes:

### Full Tunnel
All traffic is routed through the VPN.

### Split Tunnel
Only traffic destined for internal networks goes through the VPN.

In this lab, the VPN is configured to allow access to internal networks while maintaining normal internet functionality.

---

## Validation

The VPN solution was validated through:

---

### Connectivity Testing

- Successful handshake between client and firewall  
- VPN IP assigned correctly  

---

### Access Testing

- Access to Clients network successful  
- Access to DMZ successful  
- No access to firewall  

---

### Segmentation Testing

- Guest network (without VPN) cannot access internal resources  
- VPN client can access allowed networks  

---

## Key Observations

- VPN requires reachable endpoint before tunnel establishment  
- Firewall rules must be applied on the ingress interface  
- VPN clients must not be treated as fully trusted  
- Segmentation must still be enforced after VPN connection  

---

## Security Considerations

- VPN expands the attack surface if not controlled  
- Access should be limited to required resources only  
- Further hardening can include:
  - restricting specific ports
  - limiting access to specific hosts
  - adding authentication layers (MFA in real environments)

---

## Summary

This phase introduces secure remote access into the environment.

The implementation demonstrates:

- VPN-based network access  
- Controlled trust elevation  
- Integration with segmented architecture  
- Enforcement of least privilege through firewall rules  

The result is a realistic simulation of enterprise remote access design.